# sandbox_telemetry_parse — 2026-12-17 23:47:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5242719 lines=11381
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5111 |
| `process_role_sample` | 5111 |
| `store_fuse_start` | 1149 |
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
| `chromeBrowserPssKb` | {'int': 5111} |
| `chromeGpuPssKb` | {'int': 5111} |
| `chromeOtherPssKb` | {'int': 5111} |
| `chromeProcesses` | {'int': 5111} |
| `chromeProfiles` | {'int': 5111} |
| `chromeRendererMaxPssKb` | {'int': 5111} |
| `chromeRendererPssKb` | {'int': 5111} |
| `chromeRenderers` | {'int': 5111} |
| `chromeTabs` | {'int': 5111} |
| `chromeTabsProbedProfiles` | {'int': 5111} |
| `chromeUtilityPssKb` | {'int': 5111} |
| `desktopPssKb` | {'int': 5111} |
| `hostPssKb` | {'int': 5111} |
| `kind` | {'str': 5111} |
| `memAvailableKb` | {'int': 5111} |
| `memTotalKb` | {'int': 5111} |
| `otherPssKb` | {'int': 5111} |
| `processes` | {'int': 5111} |
| `pssFallbackProcesses` | {'int': 5111} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5111} |
| `boundedLogPssKb` | {'int': 5111} |
| `boxNodeOtherPssKb` | {'int': 5111} |
| `cookiePersistPssKb` | {'int': 5111} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5111} |
| `execDaemonWindowProcesses` | {'int': 5111} |
| `execDaemonWindowPssKb` | {'int': 5111} |
| `kind` | {'str': 5111} |
| `playwrightServerPssKb` | {'int': 5111} |
| `playwrightWorkerPssKb` | {'int': 5111} |
| `sandHostPssKb` | {'int': 5111} |
| `sessionSyncPssKb` | {'int': 5111} |
| `supervisorPssKb` | {'int': 5111} |
| `uaGovernorPssKb` | {'int': 5111} |
| `unrecognizedNodeProcesses` | {'int': 5111} |
| `unrecognizedNodePssKb` | {'int': 5111} |
| `webBotAuthPssKb` | {'int': 5111} |
| `windowRouterPssKb` | {'int': 5111} |
| `xfcePanelPssKb` | {'int': 5111} |
| `xvfbPssKb` | {'int': 5111} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1149} |
| `kind` | {'str': 1149} |
| `source` | {'str': 1149} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5111 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
