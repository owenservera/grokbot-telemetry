# sandbox_telemetry_parse — 2026-12-17 23:42:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5237664 lines=11371
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5106 |
| `process_role_sample` | 5106 |
| `store_fuse_start` | 1149 |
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
| `chromeBrowserPssKb` | {'int': 5106} |
| `chromeGpuPssKb` | {'int': 5106} |
| `chromeOtherPssKb` | {'int': 5106} |
| `chromeProcesses` | {'int': 5106} |
| `chromeProfiles` | {'int': 5106} |
| `chromeRendererMaxPssKb` | {'int': 5106} |
| `chromeRendererPssKb` | {'int': 5106} |
| `chromeRenderers` | {'int': 5106} |
| `chromeTabs` | {'int': 5106} |
| `chromeTabsProbedProfiles` | {'int': 5106} |
| `chromeUtilityPssKb` | {'int': 5106} |
| `desktopPssKb` | {'int': 5106} |
| `hostPssKb` | {'int': 5106} |
| `kind` | {'str': 5106} |
| `memAvailableKb` | {'int': 5106} |
| `memTotalKb` | {'int': 5106} |
| `otherPssKb` | {'int': 5106} |
| `processes` | {'int': 5106} |
| `pssFallbackProcesses` | {'int': 5106} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5106} |
| `boundedLogPssKb` | {'int': 5106} |
| `boxNodeOtherPssKb` | {'int': 5106} |
| `cookiePersistPssKb` | {'int': 5106} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5106} |
| `execDaemonWindowProcesses` | {'int': 5106} |
| `execDaemonWindowPssKb` | {'int': 5106} |
| `kind` | {'str': 5106} |
| `playwrightServerPssKb` | {'int': 5106} |
| `playwrightWorkerPssKb` | {'int': 5106} |
| `sandHostPssKb` | {'int': 5106} |
| `sessionSyncPssKb` | {'int': 5106} |
| `supervisorPssKb` | {'int': 5106} |
| `uaGovernorPssKb` | {'int': 5106} |
| `unrecognizedNodeProcesses` | {'int': 5106} |
| `unrecognizedNodePssKb` | {'int': 5106} |
| `webBotAuthPssKb` | {'int': 5106} |
| `windowRouterPssKb` | {'int': 5106} |
| `xfcePanelPssKb` | {'int': 5106} |
| `xvfbPssKb` | {'int': 5106} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1149} |
| `kind` | {'str': 1149} |
| `source` | {'str': 1149} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5106 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
