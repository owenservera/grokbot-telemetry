# sandbox_telemetry_parse — 2026-12-14 16:17:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1728168 lines=3813
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1688 |
| `process_role_sample` | 1688 |
| `store_fuse_start` | 429 |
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
| `chromeBrowserPssKb` | {'int': 1688} |
| `chromeGpuPssKb` | {'int': 1688} |
| `chromeOtherPssKb` | {'int': 1688} |
| `chromeProcesses` | {'int': 1688} |
| `chromeProfiles` | {'int': 1688} |
| `chromeRendererMaxPssKb` | {'int': 1688} |
| `chromeRendererPssKb` | {'int': 1688} |
| `chromeRenderers` | {'int': 1688} |
| `chromeTabs` | {'int': 1688} |
| `chromeTabsProbedProfiles` | {'int': 1688} |
| `chromeUtilityPssKb` | {'int': 1688} |
| `desktopPssKb` | {'int': 1688} |
| `hostPssKb` | {'int': 1688} |
| `kind` | {'str': 1688} |
| `memAvailableKb` | {'int': 1688} |
| `memTotalKb` | {'int': 1688} |
| `otherPssKb` | {'int': 1688} |
| `processes` | {'int': 1688} |
| `pssFallbackProcesses` | {'int': 1688} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1688} |
| `boundedLogPssKb` | {'int': 1688} |
| `boxNodeOtherPssKb` | {'int': 1688} |
| `cookiePersistPssKb` | {'int': 1688} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1688} |
| `execDaemonWindowProcesses` | {'int': 1688} |
| `execDaemonWindowPssKb` | {'int': 1688} |
| `kind` | {'str': 1688} |
| `playwrightServerPssKb` | {'int': 1688} |
| `playwrightWorkerPssKb` | {'int': 1688} |
| `sandHostPssKb` | {'int': 1688} |
| `sessionSyncPssKb` | {'int': 1688} |
| `supervisorPssKb` | {'int': 1688} |
| `uaGovernorPssKb` | {'int': 1688} |
| `unrecognizedNodeProcesses` | {'int': 1688} |
| `unrecognizedNodePssKb` | {'int': 1688} |
| `webBotAuthPssKb` | {'int': 1688} |
| `windowRouterPssKb` | {'int': 1688} |
| `xfcePanelPssKb` | {'int': 1688} |
| `xvfbPssKb` | {'int': 1688} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 429} |
| `kind` | {'str': 429} |
| `source` | {'str': 429} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1688 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
