# sandbox_telemetry_parse — 2026-12-22 23:51:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8006708 lines=17376
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7810 |
| `process_role_sample` | 7810 |
| `store_fuse_start` | 1744 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7810} |
| `chromeGpuPssKb` | {'int': 7810} |
| `chromeOtherPssKb` | {'int': 7810} |
| `chromeProcesses` | {'int': 7810} |
| `chromeProfiles` | {'int': 7810} |
| `chromeRendererMaxPssKb` | {'int': 7810} |
| `chromeRendererPssKb` | {'int': 7810} |
| `chromeRenderers` | {'int': 7810} |
| `chromeTabs` | {'int': 7810} |
| `chromeTabsProbedProfiles` | {'int': 7810} |
| `chromeUtilityPssKb` | {'int': 7810} |
| `desktopPssKb` | {'int': 7810} |
| `hostPssKb` | {'int': 7810} |
| `kind` | {'str': 7810} |
| `memAvailableKb` | {'int': 7810} |
| `memTotalKb` | {'int': 7810} |
| `otherPssKb` | {'int': 7810} |
| `processes` | {'int': 7810} |
| `pssFallbackProcesses` | {'int': 7810} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7810} |
| `boundedLogPssKb` | {'int': 7810} |
| `boxNodeOtherPssKb` | {'int': 7810} |
| `cookiePersistPssKb` | {'int': 7810} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7810} |
| `execDaemonWindowProcesses` | {'int': 7810} |
| `execDaemonWindowPssKb` | {'int': 7810} |
| `kind` | {'str': 7810} |
| `playwrightServerPssKb` | {'int': 7810} |
| `playwrightWorkerPssKb` | {'int': 7810} |
| `sandHostPssKb` | {'int': 7810} |
| `sessionSyncPssKb` | {'int': 7810} |
| `supervisorPssKb` | {'int': 7810} |
| `uaGovernorPssKb` | {'int': 7810} |
| `unrecognizedNodeProcesses` | {'int': 7810} |
| `unrecognizedNodePssKb` | {'int': 7810} |
| `webBotAuthPssKb` | {'int': 7810} |
| `windowRouterPssKb` | {'int': 7810} |
| `xfcePanelPssKb` | {'int': 7810} |
| `xvfbPssKb` | {'int': 7810} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1744} |
| `kind` | {'str': 1744} |
| `source` | {'str': 1744} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7810 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
