Class `.grid` allows three types of modifications: alignment in both dimensions and order of columns. 

All of these modifications can be applied only on selected devices using respective *device postfixes*, e.g. `.grid--right--palm` or `.grid--rev--desk`. They–similar to sizes–propagate to larger devices in a mobile-first manner.

The default modifications are applied automatically and can be used to revert a change on other device, e.g. `.grid--right--palm..grid--left..grid--center`.

[See the example](http://lmc-eu.github.io/emerald/demo/grid-positions.html)

## Horizontal alignment
`.grid--left` (default)

`.grid--center`

`.grid--right`

## Vertical alignment
`.grid--top` (default)

`.grid--middle`

`.grid--bottom`

## Order on a line
`.grid--obv` *Obverse* (default)

`.grid--rev` *Reverse*