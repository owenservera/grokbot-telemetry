# sandbox_telemetry_parse — 2026-12-16 15:52:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3778802 lines=8246
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3684 |
| `process_role_sample` | 3684 |
| `store_fuse_start` | 868 |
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
| `chromeBrowserPssKb` | {'int': 3684} |
| `chromeGpuPssKb` | {'int': 3684} |
| `chromeOtherPssKb` | {'int': 3684} |
| `chromeProcesses` | {'int': 3684} |
| `chromeProfiles` | {'int': 3684} |
| `chromeRendererMaxPssKb` | {'int': 3684} |
| `chromeRendererPssKb` | {'int': 3684} |
| `chromeRenderers` | {'int': 3684} |
| `chromeTabs` | {'int': 3684} |
| `chromeTabsProbedProfiles` | {'int': 3684} |
| `chromeUtilityPssKb` | {'int': 3684} |
| `desktopPssKb` | {'int': 3684} |
| `hostPssKb` | {'int': 3684} |
| `kind` | {'str': 3684} |
| `memAvailableKb` | {'int': 3684} |
| `memTotalKb` | {'int': 3684} |
| `otherPssKb` | {'int': 3684} |
| `processes` | {'int': 3684} |
| `pssFallbackProcesses` | {'int': 3684} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3684} |
| `boundedLogPssKb` | {'int': 3684} |
| `boxNodeOtherPssKb` | {'int': 3684} |
| `cookiePersistPssKb` | {'int': 3684} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3684} |
| `execDaemonWindowProcesses` | {'int': 3684} |
| `execDaemonWindowPssKb` | {'int': 3684} |
| `kind` | {'str': 3684} |
| `playwrightServerPssKb` | {'int': 3684} |
| `playwrightWorkerPssKb` | {'int': 3684} |
| `sandHostPssKb` | {'int': 3684} |
| `sessionSyncPssKb` | {'int': 3684} |
| `supervisorPssKb` | {'int': 3684} |
| `uaGovernorPssKb` | {'int': 3684} |
| `unrecognizedNodeProcesses` | {'int': 3684} |
| `unrecognizedNodePssKb` | {'int': 3684} |
| `webBotAuthPssKb` | {'int': 3684} |
| `windowRouterPssKb` | {'int': 3684} |
| `xfcePanelPssKb` | {'int': 3684} |
| `xvfbPssKb` | {'int': 3684} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 868} |
| `kind` | {'str': 868} |
| `source` | {'str': 868} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3684 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
