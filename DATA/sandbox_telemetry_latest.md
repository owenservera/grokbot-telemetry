# sandbox_telemetry_parse — 2026-12-21 20:08:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6869150 lines=14898
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6702 |
| `process_role_sample` | 6702 |
| `store_fuse_start` | 1482 |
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
| `chromeBrowserPssKb` | {'int': 6702} |
| `chromeGpuPssKb` | {'int': 6702} |
| `chromeOtherPssKb` | {'int': 6702} |
| `chromeProcesses` | {'int': 6702} |
| `chromeProfiles` | {'int': 6702} |
| `chromeRendererMaxPssKb` | {'int': 6702} |
| `chromeRendererPssKb` | {'int': 6702} |
| `chromeRenderers` | {'int': 6702} |
| `chromeTabs` | {'int': 6702} |
| `chromeTabsProbedProfiles` | {'int': 6702} |
| `chromeUtilityPssKb` | {'int': 6702} |
| `desktopPssKb` | {'int': 6702} |
| `hostPssKb` | {'int': 6702} |
| `kind` | {'str': 6702} |
| `memAvailableKb` | {'int': 6702} |
| `memTotalKb` | {'int': 6702} |
| `otherPssKb` | {'int': 6702} |
| `processes` | {'int': 6702} |
| `pssFallbackProcesses` | {'int': 6702} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6702} |
| `boundedLogPssKb` | {'int': 6702} |
| `boxNodeOtherPssKb` | {'int': 6702} |
| `cookiePersistPssKb` | {'int': 6702} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6702} |
| `execDaemonWindowProcesses` | {'int': 6702} |
| `execDaemonWindowPssKb` | {'int': 6702} |
| `kind` | {'str': 6702} |
| `playwrightServerPssKb` | {'int': 6702} |
| `playwrightWorkerPssKb` | {'int': 6702} |
| `sandHostPssKb` | {'int': 6702} |
| `sessionSyncPssKb` | {'int': 6702} |
| `supervisorPssKb` | {'int': 6702} |
| `uaGovernorPssKb` | {'int': 6702} |
| `unrecognizedNodeProcesses` | {'int': 6702} |
| `unrecognizedNodePssKb` | {'int': 6702} |
| `webBotAuthPssKb` | {'int': 6702} |
| `windowRouterPssKb` | {'int': 6702} |
| `xfcePanelPssKb` | {'int': 6702} |
| `xvfbPssKb` | {'int': 6702} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1482} |
| `kind` | {'str': 1482} |
| `source` | {'str': 1482} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6702 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
