# Summary

Make it possible for `st.tabs`, `st.expander`, and `st.popover` content to run lazily (only when opened/active), instead of always executing on every rerun.

# Problem statement

Currently, tabs, expanders and popovers always execute their content, even if not visible:

```python
with st.expander("Show details"):
    slow_function()  # runs even if expander is closed

tab1, tab2 = st.tabs(["One", "Two"])
with tab2:
    slow_function()  # runs even if Tab 2 is not active
```

This ensures instant visibility when toggled, but it slows apps significantly when hidden content is expensive to compute.

Requests:
- (230 👍) streamlit/streamlit#6004
- (93 👍) streamlit/streamlit#2399

Related:
- (79 👍) streamlit/streamlit#8239 -> should explore in parallel in case there's some implementation overlap to this feature
- (68 👍) streamlit/streamlit#8265 -> probably separate but should keep an eye on this since it's also about controlling state
- (6 👍) streamlit/streamlit#6370 -> same, probably separate


# Proposed solution

Add an `on_change`/`rerun` parameter to expanders and tabs that enables lazy execution.

## API

### Option 1: Boolean evaluation of container

```python
exp = st.expander("Show details", on_change="rerun")
if exp:  # True if open
    with exp:
        st.write("Expander is open")
```

```python
tab1, tab2 = st.tabs(["A", "B"], on_change="rerun")
if tab1:  # True if active
    with tab1:
        st.write("Tab A active")
elif tab2:
    with tab2:
        st.write("Tab B active")
```

Pros: Clean, readable, minimal changes.
Cons: Slight “magic” in truthiness of DGs.

### Option 2: Session state value

```python
st.tabs(["A", "B"], key="tabs", on_change="rerun")
if st.session_state.tabs == "A":
    ...
```

Pros: Explicit, consistent with widgets.
Cons: Verbose, less ergonomic for common case.

### Option 3: DG attribute

```python
exp = st.expander("Expand me", on_change="rerun")
if exp.open:
    with exp:
        st.write("Content")

tab1, tab2 = st.tabs(["A", "B"], on_change="rerun")
if tab1.open:
    ...
```

Pros: Explicit, type-safe, extendable (`.update()` APIs later).
Cons: Slightly wordier than Option 1.


## Behavior

* When `on_change="rerun"`, interaction triggers rerun.
* Only active container executes its code.
* Inactive containers are skipped, unless already cached or explicitly persisted.

# Checklist

TBD