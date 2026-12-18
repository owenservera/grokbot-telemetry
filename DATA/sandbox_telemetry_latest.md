# sandbox_telemetry_parse — 2026-12-18 16:09:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5941713 lines=12890
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5795 |
| `process_role_sample` | 5795 |
| `store_fuse_start` | 1290 |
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
| `chromeBrowserPssKb` | {'int': 5795} |
| `chromeGpuPssKb` | {'int': 5795} |
| `chromeOtherPssKb` | {'int': 5795} |
| `chromeProcesses` | {'int': 5795} |
| `chromeProfiles` | {'int': 5795} |
| `chromeRendererMaxPssKb` | {'int': 5795} |
| `chromeRendererPssKb` | {'int': 5795} |
| `chromeRenderers` | {'int': 5795} |
| `chromeTabs` | {'int': 5795} |
| `chromeTabsProbedProfiles` | {'int': 5795} |
| `chromeUtilityPssKb` | {'int': 5795} |
| `desktopPssKb` | {'int': 5795} |
| `hostPssKb` | {'int': 5795} |
| `kind` | {'str': 5795} |
| `memAvailableKb` | {'int': 5795} |
| `memTotalKb` | {'int': 5795} |
| `otherPssKb` | {'int': 5795} |
| `processes` | {'int': 5795} |
| `pssFallbackProcesses` | {'int': 5795} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5795} |
| `boundedLogPssKb` | {'int': 5795} |
| `boxNodeOtherPssKb` | {'int': 5795} |
| `cookiePersistPssKb` | {'int': 5795} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5795} |
| `execDaemonWindowProcesses` | {'int': 5795} |
| `execDaemonWindowPssKb` | {'int': 5795} |
| `kind` | {'str': 5795} |
| `playwrightServerPssKb` | {'int': 5795} |
| `playwrightWorkerPssKb` | {'int': 5795} |
| `sandHostPssKb` | {'int': 5795} |
| `sessionSyncPssKb` | {'int': 5795} |
| `supervisorPssKb` | {'int': 5795} |
| `uaGovernorPssKb` | {'int': 5795} |
| `unrecognizedNodeProcesses` | {'int': 5795} |
| `unrecognizedNodePssKb` | {'int': 5795} |
| `webBotAuthPssKb` | {'int': 5795} |
| `windowRouterPssKb` | {'int': 5795} |
| `xfcePanelPssKb` | {'int': 5795} |
| `xvfbPssKb` | {'int': 5795} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1290} |
| `kind` | {'str': 1290} |
| `source` | {'str': 1290} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5795 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
