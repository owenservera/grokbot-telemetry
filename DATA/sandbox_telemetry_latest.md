# sandbox_telemetry_parse — 2026-12-16 03:58:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3259564 lines=7134
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3178 |
| `process_role_sample` | 3178 |
| `store_fuse_start` | 768 |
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
| `chromeBrowserPssKb` | {'int': 3178} |
| `chromeGpuPssKb` | {'int': 3178} |
| `chromeOtherPssKb` | {'int': 3178} |
| `chromeProcesses` | {'int': 3178} |
| `chromeProfiles` | {'int': 3178} |
| `chromeRendererMaxPssKb` | {'int': 3178} |
| `chromeRendererPssKb` | {'int': 3178} |
| `chromeRenderers` | {'int': 3178} |
| `chromeTabs` | {'int': 3178} |
| `chromeTabsProbedProfiles` | {'int': 3178} |
| `chromeUtilityPssKb` | {'int': 3178} |
| `desktopPssKb` | {'int': 3178} |
| `hostPssKb` | {'int': 3178} |
| `kind` | {'str': 3178} |
| `memAvailableKb` | {'int': 3178} |
| `memTotalKb` | {'int': 3178} |
| `otherPssKb` | {'int': 3178} |
| `processes` | {'int': 3178} |
| `pssFallbackProcesses` | {'int': 3178} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3178} |
| `boundedLogPssKb` | {'int': 3178} |
| `boxNodeOtherPssKb` | {'int': 3178} |
| `cookiePersistPssKb` | {'int': 3178} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3178} |
| `execDaemonWindowProcesses` | {'int': 3178} |
| `execDaemonWindowPssKb` | {'int': 3178} |
| `kind` | {'str': 3178} |
| `playwrightServerPssKb` | {'int': 3178} |
| `playwrightWorkerPssKb` | {'int': 3178} |
| `sandHostPssKb` | {'int': 3178} |
| `sessionSyncPssKb` | {'int': 3178} |
| `supervisorPssKb` | {'int': 3178} |
| `uaGovernorPssKb` | {'int': 3178} |
| `unrecognizedNodeProcesses` | {'int': 3178} |
| `unrecognizedNodePssKb` | {'int': 3178} |
| `webBotAuthPssKb` | {'int': 3178} |
| `windowRouterPssKb` | {'int': 3178} |
| `xfcePanelPssKb` | {'int': 3178} |
| `xvfbPssKb` | {'int': 3178} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 768} |
| `kind` | {'str': 768} |
| `source` | {'str': 768} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3178 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
