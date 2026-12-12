# @mapconductor/js-for-googlemaps

The framework-independent half of the MapConductor Google Maps provider:
providers and controllers for the 2D map and the 3D (`Map3DElement`) map,
overlay renderers, designs, view state and zoom/altitude conversion. UI
bindings add only the map views on top: `@mapconductor/vue-for-googlemaps`
today, `react-for-googlemaps` later (see `../VUE_PORT.md`).

Moved out of react-for-googlemaps without behaviour changes. Until
react-for-googlemaps is switched over, the same code exists in both places:
fix bugs in both.

Apps do not install this directly; it comes with the binding package.
`./state` is a native-safe entry (designs and view state only, no Maps JS API
loader).

```shell
npm run build   # tsup (index + state)
npm test        # node:test cases, no DOM needed
```
