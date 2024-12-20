# Summary

Add `value` argument to `st.selectbox` to set the default value.

# Problem statement

Today, in order to set a default value in `st.selectbox` you need to use the `index` argument, like this:

```py
transportation_modes = [
  "Planes",
  "Trains",
  "Automobiles",
]

st.selectbox("Mode of transportartion", options=transportation_modes, index=1)
```  

However, many times you don't know the position of the default value in the `options` list ahead of time, forcing you to do the following: 

```py
transportation_modes = get_transportation_modes_for_city(city)

st.selectbox(
  "Mode of transportartion",
  options=transportation_modes,
  index=transportation_modes.index("Trains"),
)
```

This isn't a big deal, but it's just a lot of typing for something that is a very common pattern.

Can we make this pattern simpler? 

## Goals
* Make it easier to set the selected value by value (rather than by index)
* Backward compatibility. Whatever we do here should not break existing uses of `st.selectbox`

## Non-goals
none

# Proposed solution

Introduce a `value` argument to `st.selectbox`:
```py
st.selectbox(
  "Mode of transportartion",
  options=transportation_modes,
  value="Trains", # 👈 THIS
)
```

## API

* **value** (any)

   The value that is preselected on first render. An exception is raised if the given value is not present in the `options` list.

   You may set `value` or `index` or neither, but not both.

**Notice that the return value is unchanged.** No matter whether you pass an `index` or a `value`, the return value of `st.selectbox` will always be the selected _value_ (not the selected _index_).

## Behavior

No change to UI behavior.

The only interesting change to the API behavior is the interaction of `index` with `value`:

| `index` | `value` | behavior |
|--------|--------|-----------|
| unset | unset | 0th element is selected (default) |
| unset | set to valid value | element is selected based on `value` |
| unset | set to invalid value | Exception |
| set to valid index | unset | element is selected based on `index` |
| set to invalid index | unset | Exception |
| set | set | Exception |
 
## Design

No change.

## Metrics

* Impact on metrics: none
* Requires new metrics: no

## Other solutions considered

<details><summary>Allow <code>index</code> to support values</summary>

```py
st.selectbox(..., index="Trains")
```

Pros
* Keeps the API simple (arguably!)

Cons
* Semantically weird: the `index` of an option is its position in the list. But here we'd be supporting setting the index to the option's value itself, which is odd.
* Doesn't work when the selectbox's values are numeric. This may sound somewhat edge-casey, but is actually not all that rare.
    * A solution here would be to treat the value as a string in that case: `index=2` means index of 2, but `index="2"` means value 2. This may be an OK solution since `"2"` (string) refers to the label shown to the user (a string).   
</details>

<details><summary>Introduce a <code>value</code> argument ✅ <strong>CURRENT PREFERENCE</strong></summary>

```py
st.selectbox(..., value="Trains")
```
Pros
* Semantic. "Value" is the exact thing we're setting here.
* Aligns with the return value of `st.selectbox`

Cons
* It's always odd to have an option (`value`) that can only be set with another option (`index`) is or isn't set.
</details>


## Open questions

<details><summary>Argument name</summary>

* **`default`**:
   Pros
   * Semantic
   * Matches `st.multiselect`. This is great since you can switch between `selectbox` and `multiselect` by simply switching the command name in most cases.
      * However, AFAIK `multiselect` is the only command that uses the term `default` for this. So this would be adding to what is currently an API smell IMO.  
   
   Cons
   * Not all that clear about whether this is expects an index or a value
   * Having both an `index` and a `default` seems weird. Is `index` not setting the default as well?
   
* **`value`**:
   Pros
   * Semantic
   * Matches `st.text_input`, `st.number_input`, and others.

   Cons
   * Doesn't match `st.multiselect`, which uses `default`.

**CURRENT PREFERENCE:** `value`. The cons of `default` feel very close to _blockers_ to me, while the cons of `value` feel like simply a nuisance -- and they don't change the status quo. That is, even today, if you want to switch between `selectbox` and `multiselect` you have to rename `index` to `default` (and switch from indices to values).

If anything, after this is implemented I would push to have `multiselect` switch to using `value` or `values`, while still accepting the deprecated `default` argument to avoid breaking apps.
</details>

# Implementation

See https://github.com/sfc-gh-tteixeira/streamlit/tree/select_value
