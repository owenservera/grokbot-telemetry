# sandbox_telemetry_parse — 2026-12-16 17:14:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3846078 lines=8385
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3750 |
| `process_role_sample` | 3750 |
| `store_fuse_start` | 875 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 3750} |
| `chromeGpuPssKb` | {'int': 3750} |
| `chromeOtherPssKb` | {'int': 3750} |
| `chromeProcesses` | {'int': 3750} |
| `chromeProfiles` | {'int': 3750} |
| `chromeRendererMaxPssKb` | {'int': 3750} |
| `chromeRendererPssKb` | {'int': 3750} |
| `chromeRenderers` | {'int': 3750} |
| `chromeTabs` | {'int': 3750} |
| `chromeTabsProbedProfiles` | {'int': 3750} |
| `chromeUtilityPssKb` | {'int': 3750} |
| `desktopPssKb` | {'int': 3750} |
| `hostPssKb` | {'int': 3750} |
| `kind` | {'str': 3750} |
| `memAvailableKb` | {'int': 3750} |
| `memTotalKb` | {'int': 3750} |
| `otherPssKb` | {'int': 3750} |
| `processes` | {'int': 3750} |
| `pssFallbackProcesses` | {'int': 3750} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3750} |
| `boundedLogPssKb` | {'int': 3750} |
| `boxNodeOtherPssKb` | {'int': 3750} |
| `cookiePersistPssKb` | {'int': 3750} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3750} |
| `execDaemonWindowProcesses` | {'int': 3750} |
| `execDaemonWindowPssKb` | {'int': 3750} |
| `kind` | {'str': 3750} |
| `playwrightServerPssKb` | {'int': 3750} |
| `playwrightWorkerPssKb` | {'int': 3750} |
| `sandHostPssKb` | {'int': 3750} |
| `sessionSyncPssKb` | {'int': 3750} |
| `supervisorPssKb` | {'int': 3750} |
| `uaGovernorPssKb` | {'int': 3750} |
| `unrecognizedNodeProcesses` | {'int': 3750} |
| `unrecognizedNodePssKb` | {'int': 3750} |
| `webBotAuthPssKb` | {'int': 3750} |
| `windowRouterPssKb` | {'int': 3750} |
| `xfcePanelPssKb` | {'int': 3750} |
| `xvfbPssKb` | {'int': 3750} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 875} |
| `kind` | {'str': 875} |
| `source` | {'str': 875} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3750 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
