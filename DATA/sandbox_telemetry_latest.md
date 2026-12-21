# sandbox_telemetry_parse — 2026-12-21 18:01:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6781232 lines=14707
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6616 |
| `process_role_sample` | 6616 |
| `store_fuse_start` | 1463 |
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
| `chromeBrowserPssKb` | {'int': 6616} |
| `chromeGpuPssKb` | {'int': 6616} |
| `chromeOtherPssKb` | {'int': 6616} |
| `chromeProcesses` | {'int': 6616} |
| `chromeProfiles` | {'int': 6616} |
| `chromeRendererMaxPssKb` | {'int': 6616} |
| `chromeRendererPssKb` | {'int': 6616} |
| `chromeRenderers` | {'int': 6616} |
| `chromeTabs` | {'int': 6616} |
| `chromeTabsProbedProfiles` | {'int': 6616} |
| `chromeUtilityPssKb` | {'int': 6616} |
| `desktopPssKb` | {'int': 6616} |
| `hostPssKb` | {'int': 6616} |
| `kind` | {'str': 6616} |
| `memAvailableKb` | {'int': 6616} |
| `memTotalKb` | {'int': 6616} |
| `otherPssKb` | {'int': 6616} |
| `processes` | {'int': 6616} |
| `pssFallbackProcesses` | {'int': 6616} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6616} |
| `boundedLogPssKb` | {'int': 6616} |
| `boxNodeOtherPssKb` | {'int': 6616} |
| `cookiePersistPssKb` | {'int': 6616} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6616} |
| `execDaemonWindowProcesses` | {'int': 6616} |
| `execDaemonWindowPssKb` | {'int': 6616} |
| `kind` | {'str': 6616} |
| `playwrightServerPssKb` | {'int': 6616} |
| `playwrightWorkerPssKb` | {'int': 6616} |
| `sandHostPssKb` | {'int': 6616} |
| `sessionSyncPssKb` | {'int': 6616} |
| `supervisorPssKb` | {'int': 6616} |
| `uaGovernorPssKb` | {'int': 6616} |
| `unrecognizedNodeProcesses` | {'int': 6616} |
| `unrecognizedNodePssKb` | {'int': 6616} |
| `webBotAuthPssKb` | {'int': 6616} |
| `windowRouterPssKb` | {'int': 6616} |
| `xfcePanelPssKb` | {'int': 6616} |
| `xvfbPssKb` | {'int': 6616} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1463} |
| `kind` | {'str': 1463} |
| `source` | {'str': 1463} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6616 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
