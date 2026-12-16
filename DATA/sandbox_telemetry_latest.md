# sandbox_telemetry_parse — 2026-12-16 03:25:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3238012 lines=7088
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3157 |
| `process_role_sample` | 3157 |
| `store_fuse_start` | 764 |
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
| `chromeBrowserPssKb` | {'int': 3157} |
| `chromeGpuPssKb` | {'int': 3157} |
| `chromeOtherPssKb` | {'int': 3157} |
| `chromeProcesses` | {'int': 3157} |
| `chromeProfiles` | {'int': 3157} |
| `chromeRendererMaxPssKb` | {'int': 3157} |
| `chromeRendererPssKb` | {'int': 3157} |
| `chromeRenderers` | {'int': 3157} |
| `chromeTabs` | {'int': 3157} |
| `chromeTabsProbedProfiles` | {'int': 3157} |
| `chromeUtilityPssKb` | {'int': 3157} |
| `desktopPssKb` | {'int': 3157} |
| `hostPssKb` | {'int': 3157} |
| `kind` | {'str': 3157} |
| `memAvailableKb` | {'int': 3157} |
| `memTotalKb` | {'int': 3157} |
| `otherPssKb` | {'int': 3157} |
| `processes` | {'int': 3157} |
| `pssFallbackProcesses` | {'int': 3157} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3157} |
| `boundedLogPssKb` | {'int': 3157} |
| `boxNodeOtherPssKb` | {'int': 3157} |
| `cookiePersistPssKb` | {'int': 3157} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3157} |
| `execDaemonWindowProcesses` | {'int': 3157} |
| `execDaemonWindowPssKb` | {'int': 3157} |
| `kind` | {'str': 3157} |
| `playwrightServerPssKb` | {'int': 3157} |
| `playwrightWorkerPssKb` | {'int': 3157} |
| `sandHostPssKb` | {'int': 3157} |
| `sessionSyncPssKb` | {'int': 3157} |
| `supervisorPssKb` | {'int': 3157} |
| `uaGovernorPssKb` | {'int': 3157} |
| `unrecognizedNodeProcesses` | {'int': 3157} |
| `unrecognizedNodePssKb` | {'int': 3157} |
| `webBotAuthPssKb` | {'int': 3157} |
| `windowRouterPssKb` | {'int': 3157} |
| `xfcePanelPssKb` | {'int': 3157} |
| `xvfbPssKb` | {'int': 3157} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 764} |
| `kind` | {'str': 764} |
| `source` | {'str': 764} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3157 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
