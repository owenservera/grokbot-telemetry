# sandbox_telemetry_parse — 2026-12-22 19:22:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7832268 lines=16991
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7641 |
| `process_role_sample` | 7641 |
| `store_fuse_start` | 1697 |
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
| `chromeBrowserPssKb` | {'int': 7641} |
| `chromeGpuPssKb` | {'int': 7641} |
| `chromeOtherPssKb` | {'int': 7641} |
| `chromeProcesses` | {'int': 7641} |
| `chromeProfiles` | {'int': 7641} |
| `chromeRendererMaxPssKb` | {'int': 7641} |
| `chromeRendererPssKb` | {'int': 7641} |
| `chromeRenderers` | {'int': 7641} |
| `chromeTabs` | {'int': 7641} |
| `chromeTabsProbedProfiles` | {'int': 7641} |
| `chromeUtilityPssKb` | {'int': 7641} |
| `desktopPssKb` | {'int': 7641} |
| `hostPssKb` | {'int': 7641} |
| `kind` | {'str': 7641} |
| `memAvailableKb` | {'int': 7641} |
| `memTotalKb` | {'int': 7641} |
| `otherPssKb` | {'int': 7641} |
| `processes` | {'int': 7641} |
| `pssFallbackProcesses` | {'int': 7641} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7641} |
| `boundedLogPssKb` | {'int': 7641} |
| `boxNodeOtherPssKb` | {'int': 7641} |
| `cookiePersistPssKb` | {'int': 7641} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7641} |
| `execDaemonWindowProcesses` | {'int': 7641} |
| `execDaemonWindowPssKb` | {'int': 7641} |
| `kind` | {'str': 7641} |
| `playwrightServerPssKb` | {'int': 7641} |
| `playwrightWorkerPssKb` | {'int': 7641} |
| `sandHostPssKb` | {'int': 7641} |
| `sessionSyncPssKb` | {'int': 7641} |
| `supervisorPssKb` | {'int': 7641} |
| `uaGovernorPssKb` | {'int': 7641} |
| `unrecognizedNodeProcesses` | {'int': 7641} |
| `unrecognizedNodePssKb` | {'int': 7641} |
| `webBotAuthPssKb` | {'int': 7641} |
| `windowRouterPssKb` | {'int': 7641} |
| `xfcePanelPssKb` | {'int': 7641} |
| `xvfbPssKb` | {'int': 7641} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1697} |
| `kind` | {'str': 1697} |
| `source` | {'str': 1697} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7641 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
