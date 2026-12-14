# sandbox_telemetry_parse — 2026-12-14 15:17:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1680046 lines=3711
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1641 |
| `process_role_sample` | 1641 |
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
| `chromeBrowserPssKb` | {'int': 1641} |
| `chromeGpuPssKb` | {'int': 1641} |
| `chromeOtherPssKb` | {'int': 1641} |
| `chromeProcesses` | {'int': 1641} |
| `chromeProfiles` | {'int': 1641} |
| `chromeRendererMaxPssKb` | {'int': 1641} |
| `chromeRendererPssKb` | {'int': 1641} |
| `chromeRenderers` | {'int': 1641} |
| `chromeTabs` | {'int': 1641} |
| `chromeTabsProbedProfiles` | {'int': 1641} |
| `chromeUtilityPssKb` | {'int': 1641} |
| `desktopPssKb` | {'int': 1641} |
| `hostPssKb` | {'int': 1641} |
| `kind` | {'str': 1641} |
| `memAvailableKb` | {'int': 1641} |
| `memTotalKb` | {'int': 1641} |
| `otherPssKb` | {'int': 1641} |
| `processes` | {'int': 1641} |
| `pssFallbackProcesses` | {'int': 1641} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1641} |
| `boundedLogPssKb` | {'int': 1641} |
| `boxNodeOtherPssKb` | {'int': 1641} |
| `cookiePersistPssKb` | {'int': 1641} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1641} |
| `execDaemonWindowProcesses` | {'int': 1641} |
| `execDaemonWindowPssKb` | {'int': 1641} |
| `kind` | {'str': 1641} |
| `playwrightServerPssKb` | {'int': 1641} |
| `playwrightWorkerPssKb` | {'int': 1641} |
| `sandHostPssKb` | {'int': 1641} |
| `sessionSyncPssKb` | {'int': 1641} |
| `supervisorPssKb` | {'int': 1641} |
| `uaGovernorPssKb` | {'int': 1641} |
| `unrecognizedNodeProcesses` | {'int': 1641} |
| `unrecognizedNodePssKb` | {'int': 1641} |
| `webBotAuthPssKb` | {'int': 1641} |
| `windowRouterPssKb` | {'int': 1641} |
| `xfcePanelPssKb` | {'int': 1641} |
| `xvfbPssKb` | {'int': 1641} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 421} |
| `kind` | {'str': 421} |
| `source` | {'str': 421} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1641 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
