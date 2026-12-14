# sandbox_telemetry_parse — 2026-12-14 17:39:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1787707 lines=3941
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1746 |
| `process_role_sample` | 1746 |
| `store_fuse_start` | 441 |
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
| `chromeBrowserPssKb` | {'int': 1746} |
| `chromeGpuPssKb` | {'int': 1746} |
| `chromeOtherPssKb` | {'int': 1746} |
| `chromeProcesses` | {'int': 1746} |
| `chromeProfiles` | {'int': 1746} |
| `chromeRendererMaxPssKb` | {'int': 1746} |
| `chromeRendererPssKb` | {'int': 1746} |
| `chromeRenderers` | {'int': 1746} |
| `chromeTabs` | {'int': 1746} |
| `chromeTabsProbedProfiles` | {'int': 1746} |
| `chromeUtilityPssKb` | {'int': 1746} |
| `desktopPssKb` | {'int': 1746} |
| `hostPssKb` | {'int': 1746} |
| `kind` | {'str': 1746} |
| `memAvailableKb` | {'int': 1746} |
| `memTotalKb` | {'int': 1746} |
| `otherPssKb` | {'int': 1746} |
| `processes` | {'int': 1746} |
| `pssFallbackProcesses` | {'int': 1746} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1746} |
| `boundedLogPssKb` | {'int': 1746} |
| `boxNodeOtherPssKb` | {'int': 1746} |
| `cookiePersistPssKb` | {'int': 1746} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1746} |
| `execDaemonWindowProcesses` | {'int': 1746} |
| `execDaemonWindowPssKb` | {'int': 1746} |
| `kind` | {'str': 1746} |
| `playwrightServerPssKb` | {'int': 1746} |
| `playwrightWorkerPssKb` | {'int': 1746} |
| `sandHostPssKb` | {'int': 1746} |
| `sessionSyncPssKb` | {'int': 1746} |
| `supervisorPssKb` | {'int': 1746} |
| `uaGovernorPssKb` | {'int': 1746} |
| `unrecognizedNodeProcesses` | {'int': 1746} |
| `unrecognizedNodePssKb` | {'int': 1746} |
| `webBotAuthPssKb` | {'int': 1746} |
| `windowRouterPssKb` | {'int': 1746} |
| `xfcePanelPssKb` | {'int': 1746} |
| `xvfbPssKb` | {'int': 1746} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 441} |
| `kind` | {'str': 441} |
| `source` | {'str': 441} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1746 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
