# sandbox_telemetry_parse — 2026-12-21 18:22:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6796544 lines=14740
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6631 |
| `process_role_sample` | 6631 |
| `store_fuse_start` | 1466 |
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
| `chromeBrowserPssKb` | {'int': 6631} |
| `chromeGpuPssKb` | {'int': 6631} |
| `chromeOtherPssKb` | {'int': 6631} |
| `chromeProcesses` | {'int': 6631} |
| `chromeProfiles` | {'int': 6631} |
| `chromeRendererMaxPssKb` | {'int': 6631} |
| `chromeRendererPssKb` | {'int': 6631} |
| `chromeRenderers` | {'int': 6631} |
| `chromeTabs` | {'int': 6631} |
| `chromeTabsProbedProfiles` | {'int': 6631} |
| `chromeUtilityPssKb` | {'int': 6631} |
| `desktopPssKb` | {'int': 6631} |
| `hostPssKb` | {'int': 6631} |
| `kind` | {'str': 6631} |
| `memAvailableKb` | {'int': 6631} |
| `memTotalKb` | {'int': 6631} |
| `otherPssKb` | {'int': 6631} |
| `processes` | {'int': 6631} |
| `pssFallbackProcesses` | {'int': 6631} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6631} |
| `boundedLogPssKb` | {'int': 6631} |
| `boxNodeOtherPssKb` | {'int': 6631} |
| `cookiePersistPssKb` | {'int': 6631} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6631} |
| `execDaemonWindowProcesses` | {'int': 6631} |
| `execDaemonWindowPssKb` | {'int': 6631} |
| `kind` | {'str': 6631} |
| `playwrightServerPssKb` | {'int': 6631} |
| `playwrightWorkerPssKb` | {'int': 6631} |
| `sandHostPssKb` | {'int': 6631} |
| `sessionSyncPssKb` | {'int': 6631} |
| `supervisorPssKb` | {'int': 6631} |
| `uaGovernorPssKb` | {'int': 6631} |
| `unrecognizedNodeProcesses` | {'int': 6631} |
| `unrecognizedNodePssKb` | {'int': 6631} |
| `webBotAuthPssKb` | {'int': 6631} |
| `windowRouterPssKb` | {'int': 6631} |
| `xfcePanelPssKb` | {'int': 6631} |
| `xvfbPssKb` | {'int': 6631} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1466} |
| `kind` | {'str': 1466} |
| `source` | {'str': 1466} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6631 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
