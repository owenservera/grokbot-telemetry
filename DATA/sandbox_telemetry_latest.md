# sandbox_telemetry_parse — 2026-12-22 08:57:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7416573 lines=16087
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7237 |
| `process_role_sample` | 7237 |
| `store_fuse_start` | 1601 |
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
| `chromeBrowserPssKb` | {'int': 7237} |
| `chromeGpuPssKb` | {'int': 7237} |
| `chromeOtherPssKb` | {'int': 7237} |
| `chromeProcesses` | {'int': 7237} |
| `chromeProfiles` | {'int': 7237} |
| `chromeRendererMaxPssKb` | {'int': 7237} |
| `chromeRendererPssKb` | {'int': 7237} |
| `chromeRenderers` | {'int': 7237} |
| `chromeTabs` | {'int': 7237} |
| `chromeTabsProbedProfiles` | {'int': 7237} |
| `chromeUtilityPssKb` | {'int': 7237} |
| `desktopPssKb` | {'int': 7237} |
| `hostPssKb` | {'int': 7237} |
| `kind` | {'str': 7237} |
| `memAvailableKb` | {'int': 7237} |
| `memTotalKb` | {'int': 7237} |
| `otherPssKb` | {'int': 7237} |
| `processes` | {'int': 7237} |
| `pssFallbackProcesses` | {'int': 7237} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7237} |
| `boundedLogPssKb` | {'int': 7237} |
| `boxNodeOtherPssKb` | {'int': 7237} |
| `cookiePersistPssKb` | {'int': 7237} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7237} |
| `execDaemonWindowProcesses` | {'int': 7237} |
| `execDaemonWindowPssKb` | {'int': 7237} |
| `kind` | {'str': 7237} |
| `playwrightServerPssKb` | {'int': 7237} |
| `playwrightWorkerPssKb` | {'int': 7237} |
| `sandHostPssKb` | {'int': 7237} |
| `sessionSyncPssKb` | {'int': 7237} |
| `supervisorPssKb` | {'int': 7237} |
| `uaGovernorPssKb` | {'int': 7237} |
| `unrecognizedNodeProcesses` | {'int': 7237} |
| `unrecognizedNodePssKb` | {'int': 7237} |
| `webBotAuthPssKb` | {'int': 7237} |
| `windowRouterPssKb` | {'int': 7237} |
| `xfcePanelPssKb` | {'int': 7237} |
| `xvfbPssKb` | {'int': 7237} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1601} |
| `kind` | {'str': 1601} |
| `source` | {'str': 1601} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7237 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
