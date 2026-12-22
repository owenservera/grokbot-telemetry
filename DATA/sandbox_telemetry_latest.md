# sandbox_telemetry_parse — 2026-12-22 16:33:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7718005 lines=16742
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7530 |
| `process_role_sample` | 7530 |
| `store_fuse_start` | 1670 |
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
| `chromeBrowserPssKb` | {'int': 7530} |
| `chromeGpuPssKb` | {'int': 7530} |
| `chromeOtherPssKb` | {'int': 7530} |
| `chromeProcesses` | {'int': 7530} |
| `chromeProfiles` | {'int': 7530} |
| `chromeRendererMaxPssKb` | {'int': 7530} |
| `chromeRendererPssKb` | {'int': 7530} |
| `chromeRenderers` | {'int': 7530} |
| `chromeTabs` | {'int': 7530} |
| `chromeTabsProbedProfiles` | {'int': 7530} |
| `chromeUtilityPssKb` | {'int': 7530} |
| `desktopPssKb` | {'int': 7530} |
| `hostPssKb` | {'int': 7530} |
| `kind` | {'str': 7530} |
| `memAvailableKb` | {'int': 7530} |
| `memTotalKb` | {'int': 7530} |
| `otherPssKb` | {'int': 7530} |
| `processes` | {'int': 7530} |
| `pssFallbackProcesses` | {'int': 7530} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7530} |
| `boundedLogPssKb` | {'int': 7530} |
| `boxNodeOtherPssKb` | {'int': 7530} |
| `cookiePersistPssKb` | {'int': 7530} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7530} |
| `execDaemonWindowProcesses` | {'int': 7530} |
| `execDaemonWindowPssKb` | {'int': 7530} |
| `kind` | {'str': 7530} |
| `playwrightServerPssKb` | {'int': 7530} |
| `playwrightWorkerPssKb` | {'int': 7530} |
| `sandHostPssKb` | {'int': 7530} |
| `sessionSyncPssKb` | {'int': 7530} |
| `supervisorPssKb` | {'int': 7530} |
| `uaGovernorPssKb` | {'int': 7530} |
| `unrecognizedNodeProcesses` | {'int': 7530} |
| `unrecognizedNodePssKb` | {'int': 7530} |
| `webBotAuthPssKb` | {'int': 7530} |
| `windowRouterPssKb` | {'int': 7530} |
| `xfcePanelPssKb` | {'int': 7530} |
| `xvfbPssKb` | {'int': 7530} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1670} |
| `kind` | {'str': 1670} |
| `source` | {'str': 1670} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7530 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
