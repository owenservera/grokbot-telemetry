# sandbox_telemetry_parse — 2026-12-17 22:52:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5198722 lines=11288
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5068 |
| `process_role_sample` | 5068 |
| `store_fuse_start` | 1142 |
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
| `chromeBrowserPssKb` | {'int': 5068} |
| `chromeGpuPssKb` | {'int': 5068} |
| `chromeOtherPssKb` | {'int': 5068} |
| `chromeProcesses` | {'int': 5068} |
| `chromeProfiles` | {'int': 5068} |
| `chromeRendererMaxPssKb` | {'int': 5068} |
| `chromeRendererPssKb` | {'int': 5068} |
| `chromeRenderers` | {'int': 5068} |
| `chromeTabs` | {'int': 5068} |
| `chromeTabsProbedProfiles` | {'int': 5068} |
| `chromeUtilityPssKb` | {'int': 5068} |
| `desktopPssKb` | {'int': 5068} |
| `hostPssKb` | {'int': 5068} |
| `kind` | {'str': 5068} |
| `memAvailableKb` | {'int': 5068} |
| `memTotalKb` | {'int': 5068} |
| `otherPssKb` | {'int': 5068} |
| `processes` | {'int': 5068} |
| `pssFallbackProcesses` | {'int': 5068} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5068} |
| `boundedLogPssKb` | {'int': 5068} |
| `boxNodeOtherPssKb` | {'int': 5068} |
| `cookiePersistPssKb` | {'int': 5068} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5068} |
| `execDaemonWindowProcesses` | {'int': 5068} |
| `execDaemonWindowPssKb` | {'int': 5068} |
| `kind` | {'str': 5068} |
| `playwrightServerPssKb` | {'int': 5068} |
| `playwrightWorkerPssKb` | {'int': 5068} |
| `sandHostPssKb` | {'int': 5068} |
| `sessionSyncPssKb` | {'int': 5068} |
| `supervisorPssKb` | {'int': 5068} |
| `uaGovernorPssKb` | {'int': 5068} |
| `unrecognizedNodeProcesses` | {'int': 5068} |
| `unrecognizedNodePssKb` | {'int': 5068} |
| `webBotAuthPssKb` | {'int': 5068} |
| `windowRouterPssKb` | {'int': 5068} |
| `xfcePanelPssKb` | {'int': 5068} |
| `xvfbPssKb` | {'int': 5068} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1142} |
| `kind` | {'str': 1142} |
| `source` | {'str': 1142} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5068 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
