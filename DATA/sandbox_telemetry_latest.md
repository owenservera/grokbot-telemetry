# sandbox_telemetry_parse — 2026-12-21 23:16:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7011834 lines=15203
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6842 |
| `process_role_sample` | 6842 |
| `store_fuse_start` | 1507 |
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
| `chromeBrowserPssKb` | {'int': 6842} |
| `chromeGpuPssKb` | {'int': 6842} |
| `chromeOtherPssKb` | {'int': 6842} |
| `chromeProcesses` | {'int': 6842} |
| `chromeProfiles` | {'int': 6842} |
| `chromeRendererMaxPssKb` | {'int': 6842} |
| `chromeRendererPssKb` | {'int': 6842} |
| `chromeRenderers` | {'int': 6842} |
| `chromeTabs` | {'int': 6842} |
| `chromeTabsProbedProfiles` | {'int': 6842} |
| `chromeUtilityPssKb` | {'int': 6842} |
| `desktopPssKb` | {'int': 6842} |
| `hostPssKb` | {'int': 6842} |
| `kind` | {'str': 6842} |
| `memAvailableKb` | {'int': 6842} |
| `memTotalKb` | {'int': 6842} |
| `otherPssKb` | {'int': 6842} |
| `processes` | {'int': 6842} |
| `pssFallbackProcesses` | {'int': 6842} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6842} |
| `boundedLogPssKb` | {'int': 6842} |
| `boxNodeOtherPssKb` | {'int': 6842} |
| `cookiePersistPssKb` | {'int': 6842} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6842} |
| `execDaemonWindowProcesses` | {'int': 6842} |
| `execDaemonWindowPssKb` | {'int': 6842} |
| `kind` | {'str': 6842} |
| `playwrightServerPssKb` | {'int': 6842} |
| `playwrightWorkerPssKb` | {'int': 6842} |
| `sandHostPssKb` | {'int': 6842} |
| `sessionSyncPssKb` | {'int': 6842} |
| `supervisorPssKb` | {'int': 6842} |
| `uaGovernorPssKb` | {'int': 6842} |
| `unrecognizedNodeProcesses` | {'int': 6842} |
| `unrecognizedNodePssKb` | {'int': 6842} |
| `webBotAuthPssKb` | {'int': 6842} |
| `windowRouterPssKb` | {'int': 6842} |
| `xfcePanelPssKb` | {'int': 6842} |
| `xvfbPssKb` | {'int': 6842} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1507} |
| `kind` | {'str': 1507} |
| `source` | {'str': 1507} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6842 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
