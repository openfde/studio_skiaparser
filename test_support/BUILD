filegroup(
    name = "test_support",
    testonly = True,
    srcs = select({
        "//tools/base/bazel/platforms:macos-arm64": ["mac-arm/libskiaparser-test.dylib"],
        "//tools/base/bazel/platforms:macos-x86_64": ["mac/libskiaparser-test.dylib"],
        "@platforms//os:windows": ["windows/skiaparser-test.dll"],
        "@platforms//os:linux": ["linux/libskiaparser-test.so"],
    }),
    visibility = ["//tools/adt/idea/layout-inspector:__pkg__"],
)
