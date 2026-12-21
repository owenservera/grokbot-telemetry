# sandbox_telemetry_parse — 2026-12-21 21:55:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6952603 lines=15075
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6784 |
| `process_role_sample` | 6784 |
| `store_fuse_start` | 1495 |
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
| `chromeBrowserPssKb` | {'int': 6784} |
| `chromeGpuPssKb` | {'int': 6784} |
| `chromeOtherPssKb` | {'int': 6784} |
| `chromeProcesses` | {'int': 6784} |
| `chromeProfiles` | {'int': 6784} |
| `chromeRendererMaxPssKb` | {'int': 6784} |
| `chromeRendererPssKb` | {'int': 6784} |
| `chromeRenderers` | {'int': 6784} |
| `chromeTabs` | {'int': 6784} |
| `chromeTabsProbedProfiles` | {'int': 6784} |
| `chromeUtilityPssKb` | {'int': 6784} |
| `desktopPssKb` | {'int': 6784} |
| `hostPssKb` | {'int': 6784} |
| `kind` | {'str': 6784} |
| `memAvailableKb` | {'int': 6784} |
| `memTotalKb` | {'int': 6784} |
| `otherPssKb` | {'int': 6784} |
| `processes` | {'int': 6784} |
| `pssFallbackProcesses` | {'int': 6784} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6784} |
| `boundedLogPssKb` | {'int': 6784} |
| `boxNodeOtherPssKb` | {'int': 6784} |
| `cookiePersistPssKb` | {'int': 6784} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6784} |
| `execDaemonWindowProcesses` | {'int': 6784} |
| `execDaemonWindowPssKb` | {'int': 6784} |
| `kind` | {'str': 6784} |
| `playwrightServerPssKb` | {'int': 6784} |
| `playwrightWorkerPssKb` | {'int': 6784} |
| `sandHostPssKb` | {'int': 6784} |
| `sessionSyncPssKb` | {'int': 6784} |
| `supervisorPssKb` | {'int': 6784} |
| `uaGovernorPssKb` | {'int': 6784} |
| `unrecognizedNodeProcesses` | {'int': 6784} |
| `unrecognizedNodePssKb` | {'int': 6784} |
| `webBotAuthPssKb` | {'int': 6784} |
| `windowRouterPssKb` | {'int': 6784} |
| `xfcePanelPssKb` | {'int': 6784} |
| `xvfbPssKb` | {'int': 6784} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1495} |
| `kind` | {'str': 1495} |
| `source` | {'str': 1495} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6784 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
