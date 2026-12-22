# sandbox_telemetry_parse — 2026-12-23 00:40:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8045515 lines=17457
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7848 |
| `process_role_sample` | 7848 |
| `store_fuse_start` | 1749 |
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
| `chromeBrowserPssKb` | {'int': 7848} |
| `chromeGpuPssKb` | {'int': 7848} |
| `chromeOtherPssKb` | {'int': 7848} |
| `chromeProcesses` | {'int': 7848} |
| `chromeProfiles` | {'int': 7848} |
| `chromeRendererMaxPssKb` | {'int': 7848} |
| `chromeRendererPssKb` | {'int': 7848} |
| `chromeRenderers` | {'int': 7848} |
| `chromeTabs` | {'int': 7848} |
| `chromeTabsProbedProfiles` | {'int': 7848} |
| `chromeUtilityPssKb` | {'int': 7848} |
| `desktopPssKb` | {'int': 7848} |
| `hostPssKb` | {'int': 7848} |
| `kind` | {'str': 7848} |
| `memAvailableKb` | {'int': 7848} |
| `memTotalKb` | {'int': 7848} |
| `otherPssKb` | {'int': 7848} |
| `processes` | {'int': 7848} |
| `pssFallbackProcesses` | {'int': 7848} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7848} |
| `boundedLogPssKb` | {'int': 7848} |
| `boxNodeOtherPssKb` | {'int': 7848} |
| `cookiePersistPssKb` | {'int': 7848} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7848} |
| `execDaemonWindowProcesses` | {'int': 7848} |
| `execDaemonWindowPssKb` | {'int': 7848} |
| `kind` | {'str': 7848} |
| `playwrightServerPssKb` | {'int': 7848} |
| `playwrightWorkerPssKb` | {'int': 7848} |
| `sandHostPssKb` | {'int': 7848} |
| `sessionSyncPssKb` | {'int': 7848} |
| `supervisorPssKb` | {'int': 7848} |
| `uaGovernorPssKb` | {'int': 7848} |
| `unrecognizedNodeProcesses` | {'int': 7848} |
| `unrecognizedNodePssKb` | {'int': 7848} |
| `webBotAuthPssKb` | {'int': 7848} |
| `windowRouterPssKb` | {'int': 7848} |
| `xfcePanelPssKb` | {'int': 7848} |
| `xvfbPssKb` | {'int': 7848} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1749} |
| `kind` | {'str': 1749} |
| `source` | {'str': 1749} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7848 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
