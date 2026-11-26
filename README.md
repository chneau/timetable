# timetable

Capacity-constrained timetable library for Go.

`TimeTable[T]` is generic over a numeric capacity. Points are added with `Add(from, duration, capacity)`, validated with `When`, and can be combined with `Merge` or copied with `Clone`. `NoopWhen` is a pass-through implementation when no availability rule is needed.

## Install

```bash
go get github.com/chneau/timetable
```

## Test

```bash
go test ./...
```

The public API is in `timetable.go`, with tests in `timetable_test.go`.

## License

MIT
