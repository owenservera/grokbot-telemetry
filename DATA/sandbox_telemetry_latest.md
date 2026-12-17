# sandbox_telemetry_parse — 2026-12-17 21:08:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5126653 lines=11131
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4998 |
| `process_role_sample` | 4998 |
| `store_fuse_start` | 1125 |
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
| `chromeBrowserPssKb` | {'int': 4998} |
| `chromeGpuPssKb` | {'int': 4998} |
| `chromeOtherPssKb` | {'int': 4998} |
| `chromeProcesses` | {'int': 4998} |
| `chromeProfiles` | {'int': 4998} |
| `chromeRendererMaxPssKb` | {'int': 4998} |
| `chromeRendererPssKb` | {'int': 4998} |
| `chromeRenderers` | {'int': 4998} |
| `chromeTabs` | {'int': 4998} |
| `chromeTabsProbedProfiles` | {'int': 4998} |
| `chromeUtilityPssKb` | {'int': 4998} |
| `desktopPssKb` | {'int': 4998} |
| `hostPssKb` | {'int': 4998} |
| `kind` | {'str': 4998} |
| `memAvailableKb` | {'int': 4998} |
| `memTotalKb` | {'int': 4998} |
| `otherPssKb` | {'int': 4998} |
| `processes` | {'int': 4998} |
| `pssFallbackProcesses` | {'int': 4998} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4998} |
| `boundedLogPssKb` | {'int': 4998} |
| `boxNodeOtherPssKb` | {'int': 4998} |
| `cookiePersistPssKb` | {'int': 4998} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4998} |
| `execDaemonWindowProcesses` | {'int': 4998} |
| `execDaemonWindowPssKb` | {'int': 4998} |
| `kind` | {'str': 4998} |
| `playwrightServerPssKb` | {'int': 4998} |
| `playwrightWorkerPssKb` | {'int': 4998} |
| `sandHostPssKb` | {'int': 4998} |
| `sessionSyncPssKb` | {'int': 4998} |
| `supervisorPssKb` | {'int': 4998} |
| `uaGovernorPssKb` | {'int': 4998} |
| `unrecognizedNodeProcesses` | {'int': 4998} |
| `unrecognizedNodePssKb` | {'int': 4998} |
| `webBotAuthPssKb` | {'int': 4998} |
| `windowRouterPssKb` | {'int': 4998} |
| `xfcePanelPssKb` | {'int': 4998} |
| `xvfbPssKb` | {'int': 4998} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1125} |
| `kind` | {'str': 1125} |
| `source` | {'str': 1125} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4998 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
