<script lang="ts">
  import { onMount } from 'svelte';
  import {
    Download,
    Loader2,
    RefreshCw,
  } from 'lucide-svelte';

  import type {
    BlueprintField,
  } from '$lib/api/endpoints/blueprints';

  import {
    api,
  } from '$lib/api/client';

  import {
    dialogs,
  } from '$lib/stores/dialogs.svelte';

  import {
    Button,
  } from '$lib/components/ui/button';

  import TextField from './TextField.svelte';
  import SelectField from './SelectField.svelte';
  import DateTimeField from './DateTimeField.svelte';

  type ResourceRow =
    Record<string, unknown>;

  type ResourceFilterType =
    | 'text'
    | 'select'
    | 'datetime';

  type ResourceFilterOperator =
    | 'contains'
    | 'equals'
    | 'date-from'
    | 'date-to';

  interface ResourceOption {
    value: string;
    label: string;
  }

  interface ResourceFilter {
    name: string;
    type: ResourceFilterType;
    label: string;
    placeholder?: string;

    field?: string;
    fields?: string[];

    operator?: ResourceFilterOperator;

    param?: string;

    options?: unknown;
    options_from_meta?: string;
    options_from_field?: string;
  }

  interface ResourceColumnEditor {
    type: 'select';

    endpoint: string;

    method?:
      | 'post'
      | 'patch';

    payload_key?: string;

    options?: unknown;
    options_from_meta?: string;

    id_field?: string;
    response_field?: string;

    disabled?: boolean;

    save_error_message?: string;
  }

  interface ResourceColumnAction {
    label?: string;

    endpoint: string;

    method?: 'delete';

    variant?:
      | 'default'
      | 'outline'
      | 'destructive';

    capability_from_meta?: string;

    confirm_title?: string;
    confirm_message?: string;
    confirm_label?: string;
    cancel_label?: string;

    error_message?: string;
  }

  interface ResourceColumn {
    name: string;
    label: string;
    width?: string;

    format?:
      | 'text'
      | 'date'
      | 'datetime';

    editor?: ResourceColumnEditor;
    action?: ResourceColumnAction;
  }

  interface ResourceActions {
    clear?: boolean;
    refresh?: boolean;
    export?: boolean;
  }

  interface ResourceListResponse {
    data?: unknown;
    meta?: unknown;
  }

  type ResourceTableBlueprintField =
    BlueprintField & {
      endpoint?: string;
      export_endpoint?: string;
      export_filename?: string;

      export_supported_filters?: string[];

      id_key?: string;

      filters?: ResourceFilter[];
      columns?: ResourceColumn[];
      actions?: ResourceActions;

      empty_message?: string;
      filtered_empty_message?: string;
      load_error_message?: string;
    };

  interface Props {
    field: BlueprintField;
  }

  let { field }: Props = $props();

  const config = $derived(
    field as ResourceTableBlueprintField
  );

  const filters = $derived(
    Array.isArray(config.filters)
      ? config.filters
      : []
  );

  function filterSection(
    filter: unknown
  ): 'search' | 'filters' {
    if (!isRecord(filter)) {
      return 'filters';
    }

    return filter.section === 'search'
      ? 'search'
      : 'filters';
  }

  const searchFilters = $derived(
    filters.filter(
      (filter) =>
        filterSection(filter) === 'search'
    )
  );

  const secondaryFilters = $derived(
    filters.filter(
      (filter) =>
        filterSection(filter) === 'filters'
    )
  );

  const configuredColumns = $derived(
    Array.isArray(config.columns)
      ? config.columns
      : []
  );

  let filterValues =
    $state<Record<string, unknown>>({});

  let rows =
    $state<ResourceRow[]>([]);

  let metadata =
    $state<Record<string, unknown>>({});

  let loading = $state(false);
  let exporting = $state(false);

  let loadError = $state('');
  let exportError = $state('');

  let updatingRows =
    $state<Record<string, boolean>>({});

  let rowErrors =
    $state<Record<string, string>>({});

  let actingRows =
    $state<Record<string, boolean>>({});

  let actionErrors =
    $state<Record<string, string>>({});

  function isRecord(
    value: unknown
  ): value is Record<string, unknown> {
    return (
      typeof value === 'object'
      && value !== null
      && !Array.isArray(value)
    );
  }

  function textValue(
    value: unknown
  ): string {
    if (
      value === null
      || value === undefined
    ) {
      return '';
    }

    if (Array.isArray(value)) {
      return value
        .map(textValue)
        .filter(Boolean)
        .join(', ');
    }

    if (isRecord(value)) {
      try {
        return JSON.stringify(value);
      } catch {
        return '';
      }
    }

    return String(value).trim();
  }

  function valueAt(
    source: unknown,
    path: string
  ): unknown {
    if (
      !path
      || !isRecord(source)
    ) {
      return undefined;
    }

    return path
      .split('.')
      .filter(Boolean)
      .reduce<unknown>(
        (current, key) => {
          if (!isRecord(current)) {
            return undefined;
          }

          return current[key];
        },
        source
      );
  }

  function normalizedText(
    value: unknown
  ): string {
    return textValue(value).toLowerCase();
  }

  function dateKey(
    value: unknown
  ): string {
    const raw = textValue(value);

    const match = raw.match(
      /^(\d{4}-\d{2}-\d{2})/
    );

    return match?.[1] ?? '';
  }

  function normalizeOptions(
    value: unknown
  ): ResourceOption[] {
    if (Array.isArray(value)) {
      return value
        .map(
          (
            option
          ): ResourceOption | null => {
            if (isRecord(option)) {
              const optionValue = textValue(
                option.value
                ?? option.key
                ?? option.label
              );

              if (!optionValue) {
                return null;
              }

              return {
                value: optionValue,
                label: textValue(
                  option.label
                  ?? option.text
                  ?? optionValue
                ),
              };
            }

            const optionValue =
              textValue(option);

            return optionValue
              ? {
                  value: optionValue,
                  label: optionValue,
                }
              : null;
          }
        )
        .filter(
          (
            option
          ): option is ResourceOption =>
            option !== null
        );
    }

    if (isRecord(value)) {
      return Object.entries(value)
        .map(
          ([optionValue, label]) => ({
            value: optionValue,
            label: textValue(label)
              || optionValue,
          })
        );
    }

    return [];
  }

  function filterOptions(
    filter: ResourceFilter
  ): ResourceOption[] {
    if (filter.options_from_meta) {
      return normalizeOptions(
        valueAt(
          metadata,
          filter.options_from_meta
        )
      );
    }

    if (filter.options_from_field) {
      const values = new Set<string>();

      for (const row of rows) {
        const currentValue = textValue(
          valueAt(
            row,
            filter.options_from_field
          )
        );

        if (currentValue) {
          values.add(currentValue);
        }
      }

      return Array.from(values)
        .sort(
          (first, second) =>
            first.localeCompare(second)
        )
        .map(
          (optionValue) => ({
            value: optionValue,
            label: optionValue,
          })
        );
    }

    return normalizeOptions(
      filter.options
    );
  }

  function filterField(
    filter: ResourceFilter
  ): BlueprintField {
    return {
      name: `${config.name}.${filter.name}`,
      type: filter.type,
      label: filter.label,
      hide_label:
        filter.section === 'search',
      placeholder: filter.placeholder,
      options: filterOptions(filter),
    } as BlueprintField;
  }

  function filterValue(
    name: string
  ): unknown {
    return filterValues[name] ?? '';
  }

  function updateFilter(
    name: string,
    nextValue: unknown
  ): void {
    filterValues[name] = nextValue;
    exportError = '';
  }

  function activeFilterNames(): string[] {
    return filters
      .filter(
        (filter) => {
          const currentValue =
            filterValues[filter.name];

          return (
            currentValue !== ''
            && currentValue !== null
            && currentValue !== undefined
          );
        }
      )
      .map(
        (filter) => filter.name
      );
  }

  function hasActiveFilters(): boolean {
    return activeFilterNames().length > 0;
  }

  function clearFilters(): void {
    filterValues = {};
    exportError = '';
  }

  function filterOperator(
    filter: ResourceFilter
  ): ResourceFilterOperator {
    if (filter.operator) {
      return filter.operator;
    }

    if (filter.type === 'select') {
      return 'equals';
    }

    return 'contains';
  }

  function filterPaths(
    filter: ResourceFilter
  ): string[] {
    if (
      Array.isArray(filter.fields)
      && filter.fields.length > 0
    ) {
      return filter.fields;
    }

    return [
      filter.field ?? filter.name,
    ];
  }

  function rowMatchesFilter(
    row: ResourceRow,
    filter: ResourceFilter
  ): boolean {
    const rawFilterValue =
      filterValues[filter.name];

    if (
      rawFilterValue === ''
      || rawFilterValue === null
      || rawFilterValue === undefined
    ) {
      return true;
    }

    const operator =
      filterOperator(filter);

    const paths =
      filterPaths(filter);

    if (operator === 'contains') {
      const needle =
        normalizedText(rawFilterValue);

      return paths.some(
        (path) =>
          normalizedText(
            valueAt(row, path)
          ).includes(needle)
      );
    }

    if (operator === 'equals') {
      const expected =
        normalizedText(rawFilterValue);

      return paths.some(
        (path) =>
          normalizedText(
            valueAt(row, path)
          ) === expected
      );
    }

    const expectedDate =
      dateKey(rawFilterValue);

    if (!expectedDate) {
      return true;
    }

    const rowDate = dateKey(
      valueAt(
        row,
        paths[0] ?? ''
      )
    );

    if (!rowDate) {
      return false;
    }

    if (operator === 'date-from') {
      return rowDate >= expectedDate;
    }

    return rowDate <= expectedDate;
  }

  function filteredRows(): ResourceRow[] {
    if (!hasActiveFilters()) {
      return rows;
    }

    return rows.filter(
      (row) =>
        filters.every(
          (filter) =>
            rowMatchesFilter(
              row,
              filter
            )
        )
    );
  }

  function displayedColumns():
    ResourceColumn[] {
    if (configuredColumns.length > 0) {
      return configuredColumns;
    }

    const firstRow = rows[0];

    if (!firstRow) {
      return [];
    }

    return Object.keys(firstRow)
      .slice(0, 8)
      .map(
        (name) => ({
          name,
          label: name
            .replace(/[_-]+/g, ' ')
            .replace(
              /\b\w/g,
              (character) =>
                character.toUpperCase()
            ),
        })
      );
  }

  function formatCell(
    row: ResourceRow,
    column: ResourceColumn
  ): string {
    const value = valueAt(
      row,
      column.name
    );

    if (
      column.format === 'date'
    ) {
      return dateKey(value) || '—';
    }

    if (
      column.format === 'datetime'
    ) {
      const raw = textValue(value);

      if (!raw) {
        return '—';
      }

      const parsed = new Date(
        raw.replace(' ', 'T')
      );

      if (
        Number.isNaN(parsed.getTime())
      ) {
        return raw;
      }

      return new Intl.DateTimeFormat(
        undefined,
        {
          dateStyle: 'medium',
          timeStyle: 'short',
        }
      ).format(parsed);
    }

    return textValue(value) || '—';
  }

  function rowKey(
    row: ResourceRow,
    index: number
  ): string {
    const keyPath =
      config.id_key ?? 'id';

    return (
      textValue(
        valueAt(row, keyPath)
      )
      || `row-${index}`
    );
  }

  function editorOptions(
    editor: ResourceColumnEditor
  ): ResourceOption[] {
    if (editor.options_from_meta) {
      return normalizeOptions(
        valueAt(
          metadata,
          editor.options_from_meta
        )
      );
    }

    return normalizeOptions(
      editor.options
    );
  }

  function editorIdField(
    editor: ResourceColumnEditor
  ): string {
    return (
      editor.id_field
      ?? config.id_key
      ?? 'id'
    );
  }

  function editorRowId(
    row: ResourceRow,
    editor: ResourceColumnEditor
  ): string {
    return textValue(
      valueAt(
        row,
        editorIdField(editor)
      )
    );
  }

  function editorToken(
    row: ResourceRow,
    index: number,
    column: ResourceColumn
  ): string {
    const editor = column.editor;

    const identity = editor
      ? editorRowId(
          row,
          editor
        )
      : '';

    return [
      column.name,
      identity || rowKey(row, index),
    ].join(':');
  }

  function rowUpdating(
    row: ResourceRow,
    index: number,
    column: ResourceColumn
  ): boolean {
    return Boolean(
      updatingRows[
        editorToken(
          row,
          index,
          column
        )
      ]
    );
  }

  function anyRowUpdating(): boolean {
    return [
      ...Object.values(
        updatingRows
      ),
      ...Object.values(
        actingRows
      ),
    ].some(Boolean);
  }

  function rowEditorError(
    row: ResourceRow,
    index: number,
    column: ResourceColumn
  ): string | undefined {
    return (
      rowErrors[
        editorToken(
          row,
          index,
          column
        )
      ]
      || undefined
    );
  }

  function clearRowEditorError(
    token: string
  ): void {
    if (!(token in rowErrors)) {
      return;
    }

    const nextErrors = {
      ...rowErrors,
    };

    delete nextErrors[token];

    rowErrors = nextErrors;
  }

  function editorDisabled(
    row: ResourceRow,
    index: number,
    column: ResourceColumn
  ): boolean {
    const editor = column.editor;

    if (!editor) {
      return true;
    }

    if (
      editor.disabled === true
      || metadata.read_only === true
      || rowUpdating(
        row,
        index,
        column
      )
    ) {
      return true;
    }

    if (
      editor.endpoint.includes('{id}')
      && !editorRowId(
        row,
        editor
      )
    ) {
      return true;
    }

    return false;
  }

  function editorField(
    row: ResourceRow,
    index: number,
    column: ResourceColumn
  ): BlueprintField {
    const editor = column.editor;

    return {
      name: [
        config.name,
        rowKey(row, index),
        column.name,
      ].join('.'),

      type: 'select',
      label: '',

      options: editor
        ? editorOptions(editor)
        : [],

      disabled: editorDisabled(
        row,
        index,
        column
      ),
    } as BlueprintField;
  }

  function withValueAt(
    row: ResourceRow,
    path: string,
    nextValue: unknown
  ): ResourceRow {
    const segments = path
      .split('.')
      .filter(Boolean);

    if (segments.length === 0) {
      return row;
    }

    const root: ResourceRow = {
      ...row,
    };

    let target:
      Record<string, unknown> = root;

    for (
      let index = 0;
      index < segments.length - 1;
      index += 1
    ) {
      const segment = segments[index];

      const current =
        target[segment];

      const nextTarget:
        Record<string, unknown> =
          isRecord(current)
            ? {
                ...current,
              }
            : {};

      target[segment] =
        nextTarget;

      target =
        nextTarget;
    }

    target[
      segments[
        segments.length - 1
      ]
    ] = nextValue;

    return root;
  }

  function replaceRowAt(
    index: number,
    nextRow: ResourceRow
  ): void {
    if (
      index < 0
      || index >= rows.length
    ) {
      return;
    }

    const nextRows = [
      ...rows,
    ];

    nextRows[index] =
      nextRow;

    rows =
      nextRows;
  }

  function editorEndpoint(
    editor: ResourceColumnEditor,
    row: ResourceRow
  ): string {
    return editor.endpoint.replace(
      /\{([^}]+)\}/g,
      (
        _match,
        rawToken: string
      ) => {
        const token =
          rawToken.trim();

        const valuePath =
          token === 'id'
            ? editorIdField(editor)
            : token;

        const replacement =
          textValue(
            valueAt(
              row,
              valuePath
            )
          );

        if (!replacement) {
          throw new Error(
            `Resource editor endpoint value "${token}" is missing.`
          );
        }

        return encodeURIComponent(
          replacement
        );
      }
    );
  }

  function editorPayload(
    column: ResourceColumn,
    nextValue: unknown
  ): Record<string, unknown> {
    const editor = column.editor;

    return {
      [
        editor?.payload_key
        ?? column.name
      ]: nextValue,
    };
  }

  function columnActionToken(
    row: ResourceRow,
    index: number,
    column: ResourceColumn
  ): string {
    return [
      'action',
      column.name,
      rowKey(row, index),
    ].join(':');
  }

  function columnActionPending(
    row: ResourceRow,
    index: number,
    column: ResourceColumn
  ): boolean {
    return Boolean(
      actingRows[
        columnActionToken(
          row,
          index,
          column
        )
      ]
    );
  }

  function columnActionError(
    row: ResourceRow,
    index: number,
    column: ResourceColumn
  ): string | undefined {
    return (
      actionErrors[
        columnActionToken(
          row,
          index,
          column
        )
      ]
      || undefined
    );
  }

  function clearColumnActionError(
    token: string
  ): void {
    if (!(token in actionErrors)) {
      return;
    }

    const nextErrors = {
      ...actionErrors,
    };

    delete nextErrors[token];

    actionErrors = nextErrors;
  }

  function interpolateRowTemplate(
    template: string,
    row: ResourceRow,
    encodeValues = false
  ): string {
    return template.replace(
      /\{([^}]+)\}/g,
      (
        _match,
        rawPath: string
      ) => {
        const path =
          rawPath.trim();

        const replacement =
          textValue(
            valueAt(
              row,
              path
            )
          );

        if (!replacement) {
          throw new Error(
            `Resource action value "${path}" is missing.`
          );
        }

        return encodeValues
          ? encodeURIComponent(
              replacement
            )
          : replacement;
      }
    );
  }

  function columnActionAllowed(
    column: ResourceColumn
  ): boolean {
    const action = column.action;

    if (
      !action
      || metadata.read_only === true
    ) {
      return false;
    }

    const capability =
      action.capability_from_meta;

    if (!capability) {
      return true;
    }

    return valueAt(
      metadata,
      capability
    ) === true;
  }

  function columnActionDisabled(
    row: ResourceRow,
    index: number,
    column: ResourceColumn
  ): boolean {
    const action = column.action;

    if (
      !action
      || !columnActionAllowed(column)
      || columnActionPending(
        row,
        index,
        column
      )
    ) {
      return true;
    }

    try {
      interpolateRowTemplate(
        action.endpoint,
        row,
        true
      );
    } catch {
      return true;
    }

    return false;
  }

  async function executeColumnAction(
    row: ResourceRow,
    displayIndex: number,
    column: ResourceColumn
  ): Promise<void> {
    const action = column.action;

    if (
      !action
      || columnActionDisabled(
        row,
        displayIndex,
        column
      )
    ) {
      return;
    }

    const token =
      columnActionToken(
        row,
        displayIndex,
        column
      );

    clearColumnActionError(token);

    let endpoint = '';
    let title = '';
    let message = '';

    try {
      endpoint =
        interpolateRowTemplate(
          action.endpoint,
          row,
          true
        );

      title =
        interpolateRowTemplate(
          action.confirm_title
            ?? 'Confirm action',
          row
        );

      message =
        interpolateRowTemplate(
          action.confirm_message
            ?? 'Are you sure?',
          row
        );
    } catch (error) {
      actionErrors = {
        ...actionErrors,

        [token]:
          error instanceof Error
          && error.message
            ? error.message
            : action.error_message
              ?? 'The action could not be prepared.',
      };

      return;
    }

    const confirmed =
      await dialogs.confirm({
        title,
        message,

        confirmLabel:
          action.confirm_label
          ?? action.label
          ?? 'Confirm',

        cancelLabel:
          action.cancel_label
          ?? 'Cancel',

        variant:
          action.variant === 'destructive'
            ? 'destructive'
            : 'default',
      });

    if (!confirmed) {
      return;
    }

    const sourceIndex =
      rows.findIndex(
        (candidate) =>
          candidate === row
      );

    if (sourceIndex < 0) {
      actionErrors = {
        ...actionErrors,

        [token]:
          'The resource row is no longer available.',
      };

      return;
    }

    actingRows = {
      ...actingRows,
      [token]: true,
    };

    try {
      if (
        (action.method ?? 'delete')
        !== 'delete'
      ) {
        throw new Error(
          'The configured resource action method is not supported.'
        );
      }

      await api.delete<
        Record<string, unknown>
      >(endpoint);

      rows = rows.filter(
        (
          _candidate,
          index
        ) => index !== sourceIndex
      );

      const currentCount =
        metadata.count;

      if (
        typeof currentCount
        === 'number'
      ) {
        metadata = {
          ...metadata,
          count: Math.max(
            0,
            currentCount - 1
          ),
        };
      }
    } catch (error) {
      actionErrors = {
        ...actionErrors,

        [token]:
          error instanceof Error
          && error.message
            ? error.message
            : action.error_message
              ?? 'The resource action failed.',
      };
    } finally {
      const nextActingRows = {
        ...actingRows,
      };

      delete nextActingRows[token];

      actingRows =
        nextActingRows;
    }
  }

  async function updateEditableSelect(
    row: ResourceRow,
    displayIndex: number,
    column: ResourceColumn,
    nextValue: unknown
  ): Promise<void> {
    const editor = column.editor;

    if (
      !editor
      || editor.type !== 'select'
    ) {
      return;
    }

    const token =
      editorToken(
        row,
        displayIndex,
        column
      );

    if (updatingRows[token]) {
      return;
    }

    const previousValue =
      valueAt(
        row,
        column.name
      );

    if (
      textValue(previousValue)
      === textValue(nextValue)
    ) {
      clearRowEditorError(token);
      return;
    }

    const sourceIndex =
      rows.findIndex(
        (candidate) =>
          candidate === row
      );

    if (sourceIndex < 0) {
      rowErrors = {
        ...rowErrors,
        [token]:
          'The resource row is no longer available.',
      };

      return;
    }

    const previousRow =
      rows[sourceIndex];

    const optimisticRow =
      withValueAt(
        previousRow,
        column.name,
        nextValue
      );

    clearRowEditorError(token);

    updatingRows = {
      ...updatingRows,
      [token]: true,
    };

    replaceRowAt(
      sourceIndex,
      optimisticRow
    );

    try {
      const endpoint =
        editorEndpoint(
          editor,
          previousRow
        );

      const payload =
        editorPayload(
          column,
          nextValue
        );

      const response =
        editor.method === 'patch'
          ? await api.patch<ResourceRow>(
              endpoint,
              payload
            )
          : await api.post<ResourceRow>(
              endpoint,
              payload
            );

      let finalRow =
        optimisticRow;

      if (isRecord(response)) {
        finalRow = {
          ...optimisticRow,
          ...response,
        };

        const responseField =
          editor.response_field
          ?? column.name;

        const responseValue =
          valueAt(
            response,
            responseField
          );

        if (
          responseValue !== undefined
        ) {
          finalRow =
            withValueAt(
              finalRow,
              column.name,
              responseValue
            );
        }
      }

      replaceRowAt(
        sourceIndex,
        finalRow
      );
    } catch (error) {
      replaceRowAt(
        sourceIndex,
        previousRow
      );

      rowErrors = {
        ...rowErrors,

        [token]:
          error instanceof Error
          && error.message
            ? error.message
            : (
                editor.save_error_message
                ?? 'Resource could not be updated.'
              ),
      };
    } finally {
      const nextUpdating = {
        ...updatingRows,
      };

      delete nextUpdating[token];

      updatingRows =
        nextUpdating;
    }
  }

  async function loadRows(): Promise<void> {
    if (!config.endpoint) {
      loadError =
        'This resource table does not define an endpoint.';

      return;
    }

    loading = true;
    loadError = '';
    exportError = '';

    try {
      const response =
        await api.getFullBody<
          ResourceListResponse
        >(
          config.endpoint
        );

      rows = Array.isArray(
        response?.data
      )
        ? response.data.filter(
            (
              row
            ): row is ResourceRow =>
              isRecord(row)
          )
        : [];

      metadata = isRecord(
        response?.meta
      )
        ? response.meta
        : {};
    } catch (error) {
      rows = [];
      metadata = {};

      loadError =
        error instanceof Error
          ? error.message
          : (
              config.load_error_message
              ?? 'Resource data could not be loaded.'
            );
    } finally {
      loading = false;
    }
  }

  function supportedExportFilters():
    Set<string> {
    return new Set(
      Array.isArray(
        config.export_supported_filters
      )
        ? config.export_supported_filters
        : []
    );
  }

  function unsupportedExportFilters():
    string[] {
    const supported =
      supportedExportFilters();

    return activeFilterNames()
      .filter(
        (name) =>
          !supported.has(name)
      );
  }

  function exportBlocked(): boolean {
    return (
      unsupportedExportFilters()
        .length > 0
    );
  }

  function exportEndpoint(): string {
    const base =
      config.export_endpoint ?? '';

    if (!base) {
      return '';
    }

    const supported =
      supportedExportFilters();

    const params =
      new URLSearchParams();

    for (const filter of filters) {
      if (!supported.has(filter.name)) {
        continue;
      }

      const currentValue =
        filterValues[filter.name];

      if (
        currentValue === ''
        || currentValue === null
        || currentValue === undefined
      ) {
        continue;
      }

      params.set(
        filter.param ?? filter.name,
        textValue(currentValue)
      );
    }

    const query = params.toString();

    return query
      ? `${base}${
          base.includes('?')
            ? '&'
            : '?'
        }${query}`
      : base;
  }

  function filenameFromDisposition(
    disposition: string | null
  ): string {
    if (!disposition) {
      return (
        config.export_filename
        ?? 'resources.csv'
      );
    }

    const utfMatch =
      disposition.match(
        /filename\*=UTF-8''([^;]+)/i
      );

    if (utfMatch?.[1]) {
      try {
        return decodeURIComponent(
          utfMatch[1]
        );
      } catch {
        return utfMatch[1];
      }
    }

    const plainMatch =
      disposition.match(
        /filename="?([^";]+)"?/i
      );

    return (
      plainMatch?.[1]
      ?? config.export_filename
      ?? 'resources.csv'
    );
  }

  async function exportResources():
    Promise<void> {
    if (
      !config.export_endpoint
      || exportBlocked()
      || rows.length === 0
    ) {
      return;
    }

    exporting = true;
    exportError = '';

    let objectUrl = '';

    try {
      const {
        blob,
        headers,
      } = await api.fetchBlob(
        exportEndpoint()
      );

      objectUrl =
        URL.createObjectURL(blob);

      const anchor =
        document.createElement('a');

      anchor.href = objectUrl;

      anchor.download =
        filenameFromDisposition(
          headers.get(
            'Content-Disposition'
          )
        );

      anchor.hidden = true;

      document.body.appendChild(
        anchor
      );

      anchor.click();
      anchor.remove();
    } catch (error) {
      exportError =
        error instanceof Error
          ? error.message
          : 'Resource export could not be created.';
    } finally {
      if (objectUrl) {
        URL.revokeObjectURL(
          objectUrl
        );
      }

      exporting = false;
    }
  }

  onMount(
    () => {
      void loadRows();
    }
  );
</script>

<div class="w-full min-w-0 space-y-5">
  {#if searchFilters.length > 0}
    <section class="space-y-3">
      <header
        class="
          border-b
          border-border
          pb-2
        "
      >
        <h2
          class="
            text-sm
            font-semibold
            uppercase
            tracking-wider
            text-foreground
          "
        >
          Search
        </h2>
      </header>

      <div class="grid grid-cols-1 gap-4">
        {#each
          searchFilters
          as filter
          (filter.name)
        }
          <div class="min-w-0">
            {#if filter.type === 'text'}
              <TextField
                field={filterField(filter)}
                value={filterValue(filter.name)}
                onchange={(
                  nextValue: unknown
                ) =>
                  updateFilter(
                    filter.name,
                    nextValue
                  )}
              />
            {:else if filter.type === 'select'}
              <SelectField
                field={filterField(filter)}
                value={filterValue(filter.name)}
                onchange={(
                  nextValue: unknown
                ) =>
                  updateFilter(
                    filter.name,
                    nextValue
                  )}
              />
            {:else if filter.type === 'datetime'}
              <DateTimeField
                field={filterField(filter)}
                value={filterValue(filter.name)}
                onchange={(
                  nextValue: unknown
                ) =>
                  updateFilter(
                    filter.name,
                    nextValue
                  )}
              />
            {/if}
          </div>
        {/each}
      </div>
    </section>
  {/if}

  {#if secondaryFilters.length > 0}
    <section class="space-y-3">
      <header
        class="
          border-b
          border-border
          pb-2
        "
      >
        <h2
          class="
            text-sm
            font-semibold
            uppercase
            tracking-wider
            text-foreground
          "
        >
          Filters
        </h2>
      </header>

      <div
        class="
          grid
          grid-cols-1
          gap-4
          md:grid-cols-2
          xl:grid-cols-4
        "
      >
        {#each
          secondaryFilters
          as filter
          (filter.name)
        }
          <div class="min-w-0">
            {#if filter.type === 'text'}
              <TextField
                field={filterField(filter)}
                value={filterValue(filter.name)}
                onchange={(
                  nextValue: unknown
                ) =>
                  updateFilter(
                    filter.name,
                    nextValue
                  )}
              />
            {:else if filter.type === 'select'}
              <SelectField
                field={filterField(filter)}
                value={filterValue(filter.name)}
                onchange={(
                  nextValue: unknown
                ) =>
                  updateFilter(
                    filter.name,
                    nextValue
                  )}
              />
            {:else if filter.type === 'datetime'}
              <DateTimeField
                field={filterField(filter)}
                value={filterValue(filter.name)}
                onchange={(
                  nextValue: unknown
                ) =>
                  updateFilter(
                    filter.name,
                    nextValue
                  )}
              />
            {/if}
          </div>
        {/each}
      </div>
    </section>
  {/if}

  <section class="space-y-4">
    <header
      class="
        border-b
        border-border
        pb-2
      "
    >
      <h2
        class="
          text-sm
          font-semibold
          uppercase
          tracking-wider
          text-foreground
        "
      >
        Results
      </h2>
    </header>

  <div
    class="
      flex
        flex-col
        gap-3
        sm:flex-row
        sm:items-center
        sm:justify-between
    "
  >
    <p
      class="
        text-sm
        text-muted-foreground
      "
      aria-live="polite"
    >
      {#if loading}
        Loading resources…
      {:else if hasActiveFilters()}
        {filteredRows().length}
        of
        {rows.length}
        resources
      {:else}
        {rows.length}
        {rows.length === 1
          ? 'resource'
          : 'resources'}
      {/if}
    </p>

    <div
      class="
        flex
          w-full
          flex-wrap
          items-center
          justify-start
          gap-2
          sm:w-auto
          sm:justify-end
      "
    >
      {#if config.actions?.clear !== false}
        <Button
          type="button"
          size="sm"
          variant="outline"
          disabled={!hasActiveFilters()}
          onclick={clearFilters}
        >
          Clear filters
        </Button>
      {/if}

      {#if config.actions?.refresh !== false}
        <Button
          type="button"
          size="sm"
          variant="outline"
          disabled={
            loading
            || anyRowUpdating()
          }
          onclick={() => void loadRows()}
        >
          {#if loading}
            <Loader2
              size={15}
              class="animate-spin"
            />
          {:else}
            <RefreshCw size={15} />
          {/if}

          Refresh
        </Button>
      {/if}

      {#if
        config.actions?.export === true
        && config.export_endpoint
      }
        <Button
          type="button"
          size="sm"
          disabled={
            exporting
            || anyRowUpdating()
            || rows.length === 0
            || exportBlocked()
          }
          title={
            exportBlocked()
              ? 'Export is pending backend filter support.'
              : undefined
          }
          onclick={() =>
            void exportResources()}
        >
          {#if exporting}
            <Loader2
              size={15}
              class="animate-spin"
            />
          {:else}
            <Download size={15} />
          {/if}

          {exportBlocked()
            ? 'Export pending'
            : exporting
              ? 'Exporting…'
              : 'Export CSV'}
        </Button>
      {/if}
    </div>
  </div>

  {#if loadError}
    <div
      class="
        rounded-md
        border
        border-destructive/40
        bg-destructive/10
        px-4
        py-3
        text-sm
        text-destructive
      "
      role="alert"
    >
      <p>{loadError}</p>

      <div class="mt-3">
        <Button
          type="button"
          size="sm"
          variant="outline"
          onclick={() => void loadRows()}
        >
          Try again
        </Button>
      </div>
    </div>
  {/if}

  {#if exportError}
    <div
      class="
        rounded-md
        border
        border-destructive/40
        bg-destructive/10
        px-4
        py-3
        text-sm
        text-destructive
      "
      role="alert"
    >
      {exportError}
    </div>
  {/if}

  {#if loading}
    <div
      class="
        flex
        min-h-40
        items-center
        justify-center
        rounded-md
        border
        border-border
      "
      aria-busy="true"
    >
      <div
        class="
          flex
          items-center
          gap-2
          text-sm
          text-muted-foreground
        "
      >
        <Loader2
          size={20}
          class="animate-spin"
        />

        Loading resources…
      </div>
    </div>
  {:else if !loadError}
    <div
      class="
        w-full
        overflow-x-auto
        rounded-md
        border
        border-border
      "
    >
      <table
        class="
          w-full
          min-w-[64rem]
          table-fixed
        "
      >
        <thead
          class="
            sticky
            top-0
            z-10
            bg-background
          "
        >
          <tr
            class="
              border-b
              border-border
            "
          >
            {#each
              displayedColumns()
              as column
              (column.name)
            }
              <th
                class="
                  px-4
                  py-2
                  text-start
                  text-xs
                  font-medium
                  uppercase
                  tracking-wider
                  whitespace-nowrap
                  text-muted-foreground
                "
                style={
                  column.width
                    ? `width: ${column.width}`
                    : ''
                }
              >
                {column.label}
              </th>
            {/each}
          </tr>
        </thead>

        <tbody>
          {#if filteredRows().length === 0}
            <tr>
              <td
                colspan={Math.max(
                  displayedColumns().length,
                  1
                )}
                class="
                  px-4
                  py-10
                  text-center
                  text-sm
                  text-muted-foreground
                "
              >
                {hasActiveFilters()
                  ? (
                      config.filtered_empty_message
                      ?? 'No resources match the active filters.'
                    )
                  : (
                      config.empty_message
                      ?? 'No resources to display.'
                    )}
              </td>
            </tr>
          {:else}
            {#each
              filteredRows()
              as row, index
              (rowKey(row, index))
            }
              <tr
                class="
                  border-b
                  border-border
                  last:border-b-0
                "
              >
                {#each
                  displayedColumns()
                  as column
                  (column.name)
                }
                  <td
                    class="
                      px-4
                      py-3
                      text-sm
                        align-top
                        break-words
                    "
                  >
                    {#if column.action}
                      <div
                        class="
                          min-w-28
                          space-y-1.5
                        "
                      >
                        <Button
                          type="button"
                          size="sm"
                          variant={
                            column.action.variant
                              === 'destructive'
                              ? 'destructive'
                              : 'outline'
                          }
                          disabled={
                            columnActionDisabled(
                              row,
                              index,
                              column
                            )
                          }
                          onclick={() =>
                            void executeColumnAction(
                              row,
                              index,
                              column
                            )}
                        >
                          {#if
                            columnActionPending(
                              row,
                              index,
                              column
                            )
                          }
                            <Loader2
                              size={14}
                              class="animate-spin"
                            />

                            Deleting…
                          {:else}
                            {column.action.label
                              ?? 'Action'}
                          {/if}
                        </Button>

                        {#if
                          columnActionError(
                            row,
                            index,
                            column
                          )
                        }
                          <p
                            class="
                              text-xs
                              font-medium
                              text-destructive
                            "
                            role="alert"
                          >
                            {columnActionError(
                              row,
                              index,
                              column
                            )}
                          </p>
                        {/if}
                      </div>
                    {:else if
                      column.editor?.type === 'select'
                    }
                      <div class="min-w-40">
                        <SelectField
                          field={editorField(
                            row,
                            index,
                            column
                          )}
                          value={valueAt(
                            row,
                            column.name
                          )}
                          onchange={(
                            nextValue: unknown
                          ) => {
                            void updateEditableSelect(
                              row,
                              index,
                              column,
                              nextValue
                            );
                          }}
                          error={rowEditorError(
                            row,
                            index,
                            column
                          )}
                        />

                        {#if rowUpdating(
                          row,
                          index,
                          column
                        )}
                          <div
                            class="
                              mt-1
                              flex
                              items-center
                              gap-1.5
                              text-xs
                              text-muted-foreground
                            "
                            aria-live="polite"
                          >
                            <Loader2
                              size={13}
                              class="animate-spin"
                            />

                            Saving…
                          </div>
                        {/if}
                      </div>
                    {:else}
                      {formatCell(
                        row,
                        column
                      )}
                    {/if}
                  </td>
                {/each}
              </tr>
            {/each}
          {/if}
        </tbody>
      </table>
    </div>
  {/if}
  </section>
</div>
