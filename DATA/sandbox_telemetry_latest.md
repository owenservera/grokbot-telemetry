# sandbox_telemetry_parse — 2026-12-16 03:34:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3245171 lines=7103
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3164 |
| `process_role_sample` | 3164 |
| `store_fuse_start` | 765 |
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
| `chromeBrowserPssKb` | {'int': 3164} |
| `chromeGpuPssKb` | {'int': 3164} |
| `chromeOtherPssKb` | {'int': 3164} |
| `chromeProcesses` | {'int': 3164} |
| `chromeProfiles` | {'int': 3164} |
| `chromeRendererMaxPssKb` | {'int': 3164} |
| `chromeRendererPssKb` | {'int': 3164} |
| `chromeRenderers` | {'int': 3164} |
| `chromeTabs` | {'int': 3164} |
| `chromeTabsProbedProfiles` | {'int': 3164} |
| `chromeUtilityPssKb` | {'int': 3164} |
| `desktopPssKb` | {'int': 3164} |
| `hostPssKb` | {'int': 3164} |
| `kind` | {'str': 3164} |
| `memAvailableKb` | {'int': 3164} |
| `memTotalKb` | {'int': 3164} |
| `otherPssKb` | {'int': 3164} |
| `processes` | {'int': 3164} |
| `pssFallbackProcesses` | {'int': 3164} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3164} |
| `boundedLogPssKb` | {'int': 3164} |
| `boxNodeOtherPssKb` | {'int': 3164} |
| `cookiePersistPssKb` | {'int': 3164} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3164} |
| `execDaemonWindowProcesses` | {'int': 3164} |
| `execDaemonWindowPssKb` | {'int': 3164} |
| `kind` | {'str': 3164} |
| `playwrightServerPssKb` | {'int': 3164} |
| `playwrightWorkerPssKb` | {'int': 3164} |
| `sandHostPssKb` | {'int': 3164} |
| `sessionSyncPssKb` | {'int': 3164} |
| `supervisorPssKb` | {'int': 3164} |
| `uaGovernorPssKb` | {'int': 3164} |
| `unrecognizedNodeProcesses` | {'int': 3164} |
| `unrecognizedNodePssKb` | {'int': 3164} |
| `webBotAuthPssKb` | {'int': 3164} |
| `windowRouterPssKb` | {'int': 3164} |
| `xfcePanelPssKb` | {'int': 3164} |
| `xvfbPssKb` | {'int': 3164} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 765} |
| `kind` | {'str': 765} |
| `source` | {'str': 765} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3164 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
