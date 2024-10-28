To show editable fields on the UI, the server must send additional information when responding to the _**convert**_ request.

The type for the _**convert**_ response looks like this, with important properties expanded:
```typescript
export declare interface AdapterConvertResponse {
  // ...

  graphs?: Graph[];

  // ...
}

export declare interface Graph {
  // ...

  nodes: GraphNode[];

  // ...
}

export declare interface GraphNode {
  // ...

  attrs?: EditableAttributeList;

  // ...
}

export interface EditableAttribute extends KeyValue {
  editable?: EditableAttributeTypes;
}

export type EditableAttributeList = EditableAttribute[];
```

The important part here is the `EditableAttributeList`, it tells information about the atributes of a `GraphNode`. When that information includes the `editable` property, it tells the UI to make those attributes editable.

Here is an example of how that looks like:

```jsonc
// TODO
```

## Editable attribute types

### Option list

If you want to display a list of options for the node attribute, you need to use the `EditableValueListAttribute` type when sending the `editable` property.

Here is the type:
```typescript
export interface EditableValueListAttribute {
  input_type: 'value_list';
  options: string[];
}
```

The `input_type` property is fixed to `value_list`.

The `options` property is a list of strings containing the options to display. If the list doesn't include the current value of the node attribute, the current value will be added to the list.

Here is an example:
```jsonc
// TODO
```

### Integer list

It you want to display a list of integers, you need to use the `EditableIntAttribute` type when sending the `editable` property.

Here is the type:
```typsecript
export interface EditableIntAttribute {
  input_type: 'int_list';
  min_size: number;
  max_size: number;
  min_value: number;
  max_value: number;
  step: number;
}
```

The `input_type` property is fixed to `int_list`.

The `min_size` and `max_size` properties define the number of integers on the list. If your list size is dynamic, set both to different numbers.

The `min_value` and `max_value` properties are used to define the range used by the numbers, for example, the number has to be in the 0 to 10 range.

The `step` property is used to define the how much to jump each time, for example, a step of 8 means it goes like this: 8, 16, 24, 32, etc.

Here is an example:
```jsonc
// TODO
```