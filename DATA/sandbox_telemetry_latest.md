# sandbox_telemetry_parse — 2026-12-15 21:08:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2966397 lines=6498
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2893 |
| `process_role_sample` | 2893 |
| `store_fuse_start` | 702 |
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
| `chromeBrowserPssKb` | {'int': 2893} |
| `chromeGpuPssKb` | {'int': 2893} |
| `chromeOtherPssKb` | {'int': 2893} |
| `chromeProcesses` | {'int': 2893} |
| `chromeProfiles` | {'int': 2893} |
| `chromeRendererMaxPssKb` | {'int': 2893} |
| `chromeRendererPssKb` | {'int': 2893} |
| `chromeRenderers` | {'int': 2893} |
| `chromeTabs` | {'int': 2893} |
| `chromeTabsProbedProfiles` | {'int': 2893} |
| `chromeUtilityPssKb` | {'int': 2893} |
| `desktopPssKb` | {'int': 2893} |
| `hostPssKb` | {'int': 2893} |
| `kind` | {'str': 2893} |
| `memAvailableKb` | {'int': 2893} |
| `memTotalKb` | {'int': 2893} |
| `otherPssKb` | {'int': 2893} |
| `processes` | {'int': 2893} |
| `pssFallbackProcesses` | {'int': 2893} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2893} |
| `boundedLogPssKb` | {'int': 2893} |
| `boxNodeOtherPssKb` | {'int': 2893} |
| `cookiePersistPssKb` | {'int': 2893} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2893} |
| `execDaemonWindowProcesses` | {'int': 2893} |
| `execDaemonWindowPssKb` | {'int': 2893} |
| `kind` | {'str': 2893} |
| `playwrightServerPssKb` | {'int': 2893} |
| `playwrightWorkerPssKb` | {'int': 2893} |
| `sandHostPssKb` | {'int': 2893} |
| `sessionSyncPssKb` | {'int': 2893} |
| `supervisorPssKb` | {'int': 2893} |
| `uaGovernorPssKb` | {'int': 2893} |
| `unrecognizedNodeProcesses` | {'int': 2893} |
| `unrecognizedNodePssKb` | {'int': 2893} |
| `webBotAuthPssKb` | {'int': 2893} |
| `windowRouterPssKb` | {'int': 2893} |
| `xfcePanelPssKb` | {'int': 2893} |
| `xvfbPssKb` | {'int': 2893} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 702} |
| `kind` | {'str': 702} |
| `source` | {'str': 702} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2893 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
