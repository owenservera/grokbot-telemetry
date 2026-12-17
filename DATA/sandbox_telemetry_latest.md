# sandbox_telemetry_parse — 2026-12-17 16:51:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4940535 lines=10726
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4817 |
| `process_role_sample` | 4817 |
| `store_fuse_start` | 1082 |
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
| `chromeBrowserPssKb` | {'int': 4817} |
| `chromeGpuPssKb` | {'int': 4817} |
| `chromeOtherPssKb` | {'int': 4817} |
| `chromeProcesses` | {'int': 4817} |
| `chromeProfiles` | {'int': 4817} |
| `chromeRendererMaxPssKb` | {'int': 4817} |
| `chromeRendererPssKb` | {'int': 4817} |
| `chromeRenderers` | {'int': 4817} |
| `chromeTabs` | {'int': 4817} |
| `chromeTabsProbedProfiles` | {'int': 4817} |
| `chromeUtilityPssKb` | {'int': 4817} |
| `desktopPssKb` | {'int': 4817} |
| `hostPssKb` | {'int': 4817} |
| `kind` | {'str': 4817} |
| `memAvailableKb` | {'int': 4817} |
| `memTotalKb` | {'int': 4817} |
| `otherPssKb` | {'int': 4817} |
| `processes` | {'int': 4817} |
| `pssFallbackProcesses` | {'int': 4817} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4817} |
| `boundedLogPssKb` | {'int': 4817} |
| `boxNodeOtherPssKb` | {'int': 4817} |
| `cookiePersistPssKb` | {'int': 4817} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4817} |
| `execDaemonWindowProcesses` | {'int': 4817} |
| `execDaemonWindowPssKb` | {'int': 4817} |
| `kind` | {'str': 4817} |
| `playwrightServerPssKb` | {'int': 4817} |
| `playwrightWorkerPssKb` | {'int': 4817} |
| `sandHostPssKb` | {'int': 4817} |
| `sessionSyncPssKb` | {'int': 4817} |
| `supervisorPssKb` | {'int': 4817} |
| `uaGovernorPssKb` | {'int': 4817} |
| `unrecognizedNodeProcesses` | {'int': 4817} |
| `unrecognizedNodePssKb` | {'int': 4817} |
| `webBotAuthPssKb` | {'int': 4817} |
| `windowRouterPssKb` | {'int': 4817} |
| `xfcePanelPssKb` | {'int': 4817} |
| `xvfbPssKb` | {'int': 4817} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1082} |
| `kind` | {'str': 1082} |
| `source` | {'str': 1082} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4817 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
