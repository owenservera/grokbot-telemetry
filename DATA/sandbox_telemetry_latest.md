# sandbox_telemetry_parse — 2026-12-22 16:11:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7705572 lines=16714
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7518 |
| `process_role_sample` | 7518 |
| `store_fuse_start` | 1666 |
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
| `chromeBrowserPssKb` | {'int': 7518} |
| `chromeGpuPssKb` | {'int': 7518} |
| `chromeOtherPssKb` | {'int': 7518} |
| `chromeProcesses` | {'int': 7518} |
| `chromeProfiles` | {'int': 7518} |
| `chromeRendererMaxPssKb` | {'int': 7518} |
| `chromeRendererPssKb` | {'int': 7518} |
| `chromeRenderers` | {'int': 7518} |
| `chromeTabs` | {'int': 7518} |
| `chromeTabsProbedProfiles` | {'int': 7518} |
| `chromeUtilityPssKb` | {'int': 7518} |
| `desktopPssKb` | {'int': 7518} |
| `hostPssKb` | {'int': 7518} |
| `kind` | {'str': 7518} |
| `memAvailableKb` | {'int': 7518} |
| `memTotalKb` | {'int': 7518} |
| `otherPssKb` | {'int': 7518} |
| `processes` | {'int': 7518} |
| `pssFallbackProcesses` | {'int': 7518} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7518} |
| `boundedLogPssKb` | {'int': 7518} |
| `boxNodeOtherPssKb` | {'int': 7518} |
| `cookiePersistPssKb` | {'int': 7518} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7518} |
| `execDaemonWindowProcesses` | {'int': 7518} |
| `execDaemonWindowPssKb` | {'int': 7518} |
| `kind` | {'str': 7518} |
| `playwrightServerPssKb` | {'int': 7518} |
| `playwrightWorkerPssKb` | {'int': 7518} |
| `sandHostPssKb` | {'int': 7518} |
| `sessionSyncPssKb` | {'int': 7518} |
| `supervisorPssKb` | {'int': 7518} |
| `uaGovernorPssKb` | {'int': 7518} |
| `unrecognizedNodeProcesses` | {'int': 7518} |
| `unrecognizedNodePssKb` | {'int': 7518} |
| `webBotAuthPssKb` | {'int': 7518} |
| `windowRouterPssKb` | {'int': 7518} |
| `xfcePanelPssKb` | {'int': 7518} |
| `xvfbPssKb` | {'int': 7518} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1666} |
| `kind` | {'str': 1666} |
| `source` | {'str': 1666} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7518 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
