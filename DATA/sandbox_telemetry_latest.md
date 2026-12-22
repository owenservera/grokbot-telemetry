# sandbox_telemetry_parse — 2026-12-22 13:17:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7585398 lines=16455
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7401 |
| `process_role_sample` | 7401 |
| `store_fuse_start` | 1641 |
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
| `chromeBrowserPssKb` | {'int': 7401} |
| `chromeGpuPssKb` | {'int': 7401} |
| `chromeOtherPssKb` | {'int': 7401} |
| `chromeProcesses` | {'int': 7401} |
| `chromeProfiles` | {'int': 7401} |
| `chromeRendererMaxPssKb` | {'int': 7401} |
| `chromeRendererPssKb` | {'int': 7401} |
| `chromeRenderers` | {'int': 7401} |
| `chromeTabs` | {'int': 7401} |
| `chromeTabsProbedProfiles` | {'int': 7401} |
| `chromeUtilityPssKb` | {'int': 7401} |
| `desktopPssKb` | {'int': 7401} |
| `hostPssKb` | {'int': 7401} |
| `kind` | {'str': 7401} |
| `memAvailableKb` | {'int': 7401} |
| `memTotalKb` | {'int': 7401} |
| `otherPssKb` | {'int': 7401} |
| `processes` | {'int': 7401} |
| `pssFallbackProcesses` | {'int': 7401} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7401} |
| `boundedLogPssKb` | {'int': 7401} |
| `boxNodeOtherPssKb` | {'int': 7401} |
| `cookiePersistPssKb` | {'int': 7401} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7401} |
| `execDaemonWindowProcesses` | {'int': 7401} |
| `execDaemonWindowPssKb` | {'int': 7401} |
| `kind` | {'str': 7401} |
| `playwrightServerPssKb` | {'int': 7401} |
| `playwrightWorkerPssKb` | {'int': 7401} |
| `sandHostPssKb` | {'int': 7401} |
| `sessionSyncPssKb` | {'int': 7401} |
| `supervisorPssKb` | {'int': 7401} |
| `uaGovernorPssKb` | {'int': 7401} |
| `unrecognizedNodeProcesses` | {'int': 7401} |
| `unrecognizedNodePssKb` | {'int': 7401} |
| `webBotAuthPssKb` | {'int': 7401} |
| `windowRouterPssKb` | {'int': 7401} |
| `xfcePanelPssKb` | {'int': 7401} |
| `xvfbPssKb` | {'int': 7401} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1641} |
| `kind` | {'str': 1641} |
| `source` | {'str': 1641} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7401 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
