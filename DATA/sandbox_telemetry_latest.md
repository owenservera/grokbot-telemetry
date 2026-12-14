# sandbox_telemetry_parse — 2026-12-14 18:31:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1822809 lines=4019
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1780 |
| `process_role_sample` | 1780 |
| `store_fuse_start` | 451 |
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
| `chromeBrowserPssKb` | {'int': 1780} |
| `chromeGpuPssKb` | {'int': 1780} |
| `chromeOtherPssKb` | {'int': 1780} |
| `chromeProcesses` | {'int': 1780} |
| `chromeProfiles` | {'int': 1780} |
| `chromeRendererMaxPssKb` | {'int': 1780} |
| `chromeRendererPssKb` | {'int': 1780} |
| `chromeRenderers` | {'int': 1780} |
| `chromeTabs` | {'int': 1780} |
| `chromeTabsProbedProfiles` | {'int': 1780} |
| `chromeUtilityPssKb` | {'int': 1780} |
| `desktopPssKb` | {'int': 1780} |
| `hostPssKb` | {'int': 1780} |
| `kind` | {'str': 1780} |
| `memAvailableKb` | {'int': 1780} |
| `memTotalKb` | {'int': 1780} |
| `otherPssKb` | {'int': 1780} |
| `processes` | {'int': 1780} |
| `pssFallbackProcesses` | {'int': 1780} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1780} |
| `boundedLogPssKb` | {'int': 1780} |
| `boxNodeOtherPssKb` | {'int': 1780} |
| `cookiePersistPssKb` | {'int': 1780} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1780} |
| `execDaemonWindowProcesses` | {'int': 1780} |
| `execDaemonWindowPssKb` | {'int': 1780} |
| `kind` | {'str': 1780} |
| `playwrightServerPssKb` | {'int': 1780} |
| `playwrightWorkerPssKb` | {'int': 1780} |
| `sandHostPssKb` | {'int': 1780} |
| `sessionSyncPssKb` | {'int': 1780} |
| `supervisorPssKb` | {'int': 1780} |
| `uaGovernorPssKb` | {'int': 1780} |
| `unrecognizedNodeProcesses` | {'int': 1780} |
| `unrecognizedNodePssKb` | {'int': 1780} |
| `webBotAuthPssKb` | {'int': 1780} |
| `windowRouterPssKb` | {'int': 1780} |
| `xfcePanelPssKb` | {'int': 1780} |
| `xvfbPssKb` | {'int': 1780} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 451} |
| `kind` | {'str': 451} |
| `source` | {'str': 451} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1780 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
