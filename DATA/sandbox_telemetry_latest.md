# sandbox_telemetry_parse — 2026-12-15 05:39:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2299145 lines=5048
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2244 |
| `process_role_sample` | 2244 |
| `store_fuse_start` | 552 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2244} |
| `chromeGpuPssKb` | {'int': 2244} |
| `chromeOtherPssKb` | {'int': 2244} |
| `chromeProcesses` | {'int': 2244} |
| `chromeProfiles` | {'int': 2244} |
| `chromeRendererMaxPssKb` | {'int': 2244} |
| `chromeRendererPssKb` | {'int': 2244} |
| `chromeRenderers` | {'int': 2244} |
| `chromeTabs` | {'int': 2244} |
| `chromeTabsProbedProfiles` | {'int': 2244} |
| `chromeUtilityPssKb` | {'int': 2244} |
| `desktopPssKb` | {'int': 2244} |
| `hostPssKb` | {'int': 2244} |
| `kind` | {'str': 2244} |
| `memAvailableKb` | {'int': 2244} |
| `memTotalKb` | {'int': 2244} |
| `otherPssKb` | {'int': 2244} |
| `processes` | {'int': 2244} |
| `pssFallbackProcesses` | {'int': 2244} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2244} |
| `boundedLogPssKb` | {'int': 2244} |
| `boxNodeOtherPssKb` | {'int': 2244} |
| `cookiePersistPssKb` | {'int': 2244} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2244} |
| `execDaemonWindowProcesses` | {'int': 2244} |
| `execDaemonWindowPssKb` | {'int': 2244} |
| `kind` | {'str': 2244} |
| `playwrightServerPssKb` | {'int': 2244} |
| `playwrightWorkerPssKb` | {'int': 2244} |
| `sandHostPssKb` | {'int': 2244} |
| `sessionSyncPssKb` | {'int': 2244} |
| `supervisorPssKb` | {'int': 2244} |
| `uaGovernorPssKb` | {'int': 2244} |
| `unrecognizedNodeProcesses` | {'int': 2244} |
| `unrecognizedNodePssKb` | {'int': 2244} |
| `webBotAuthPssKb` | {'int': 2244} |
| `windowRouterPssKb` | {'int': 2244} |
| `xfcePanelPssKb` | {'int': 2244} |
| `xvfbPssKb` | {'int': 2244} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 552} |
| `kind` | {'str': 552} |
| `source` | {'str': 552} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2244 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
