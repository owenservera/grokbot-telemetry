# sandbox_telemetry_parse — 2026-12-14 22:16:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1971051 lines=4344
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1924 |
| `process_role_sample` | 1924 |
| `store_fuse_start` | 488 |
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
| `chromeBrowserPssKb` | {'int': 1924} |
| `chromeGpuPssKb` | {'int': 1924} |
| `chromeOtherPssKb` | {'int': 1924} |
| `chromeProcesses` | {'int': 1924} |
| `chromeProfiles` | {'int': 1924} |
| `chromeRendererMaxPssKb` | {'int': 1924} |
| `chromeRendererPssKb` | {'int': 1924} |
| `chromeRenderers` | {'int': 1924} |
| `chromeTabs` | {'int': 1924} |
| `chromeTabsProbedProfiles` | {'int': 1924} |
| `chromeUtilityPssKb` | {'int': 1924} |
| `desktopPssKb` | {'int': 1924} |
| `hostPssKb` | {'int': 1924} |
| `kind` | {'str': 1924} |
| `memAvailableKb` | {'int': 1924} |
| `memTotalKb` | {'int': 1924} |
| `otherPssKb` | {'int': 1924} |
| `processes` | {'int': 1924} |
| `pssFallbackProcesses` | {'int': 1924} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1924} |
| `boundedLogPssKb` | {'int': 1924} |
| `boxNodeOtherPssKb` | {'int': 1924} |
| `cookiePersistPssKb` | {'int': 1924} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1924} |
| `execDaemonWindowProcesses` | {'int': 1924} |
| `execDaemonWindowPssKb` | {'int': 1924} |
| `kind` | {'str': 1924} |
| `playwrightServerPssKb` | {'int': 1924} |
| `playwrightWorkerPssKb` | {'int': 1924} |
| `sandHostPssKb` | {'int': 1924} |
| `sessionSyncPssKb` | {'int': 1924} |
| `supervisorPssKb` | {'int': 1924} |
| `uaGovernorPssKb` | {'int': 1924} |
| `unrecognizedNodeProcesses` | {'int': 1924} |
| `unrecognizedNodePssKb` | {'int': 1924} |
| `webBotAuthPssKb` | {'int': 1924} |
| `windowRouterPssKb` | {'int': 1924} |
| `xfcePanelPssKb` | {'int': 1924} |
| `xvfbPssKb` | {'int': 1924} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 488} |
| `kind` | {'str': 488} |
| `source` | {'str': 488} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1924 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
