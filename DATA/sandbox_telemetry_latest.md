# sandbox_telemetry_parse — 2026-12-14 15:07:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1669936 lines=3691
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1631 |
| `process_role_sample` | 1631 |
| `store_fuse_start` | 421 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1631} |
| `chromeGpuPssKb` | {'int': 1631} |
| `chromeOtherPssKb` | {'int': 1631} |
| `chromeProcesses` | {'int': 1631} |
| `chromeProfiles` | {'int': 1631} |
| `chromeRendererMaxPssKb` | {'int': 1631} |
| `chromeRendererPssKb` | {'int': 1631} |
| `chromeRenderers` | {'int': 1631} |
| `chromeTabs` | {'int': 1631} |
| `chromeTabsProbedProfiles` | {'int': 1631} |
| `chromeUtilityPssKb` | {'int': 1631} |
| `desktopPssKb` | {'int': 1631} |
| `hostPssKb` | {'int': 1631} |
| `kind` | {'str': 1631} |
| `memAvailableKb` | {'int': 1631} |
| `memTotalKb` | {'int': 1631} |
| `otherPssKb` | {'int': 1631} |
| `processes` | {'int': 1631} |
| `pssFallbackProcesses` | {'int': 1631} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1631} |
| `boundedLogPssKb` | {'int': 1631} |
| `boxNodeOtherPssKb` | {'int': 1631} |
| `cookiePersistPssKb` | {'int': 1631} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1631} |
| `execDaemonWindowProcesses` | {'int': 1631} |
| `execDaemonWindowPssKb` | {'int': 1631} |
| `kind` | {'str': 1631} |
| `playwrightServerPssKb` | {'int': 1631} |
| `playwrightWorkerPssKb` | {'int': 1631} |
| `sandHostPssKb` | {'int': 1631} |
| `sessionSyncPssKb` | {'int': 1631} |
| `supervisorPssKb` | {'int': 1631} |
| `uaGovernorPssKb` | {'int': 1631} |
| `unrecognizedNodeProcesses` | {'int': 1631} |
| `unrecognizedNodePssKb` | {'int': 1631} |
| `webBotAuthPssKb` | {'int': 1631} |
| `windowRouterPssKb` | {'int': 1631} |
| `xfcePanelPssKb` | {'int': 1631} |
| `xvfbPssKb` | {'int': 1631} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 421} |
| `kind` | {'str': 421} |
| `source` | {'str': 421} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1631 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
