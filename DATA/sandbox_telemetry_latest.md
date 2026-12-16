# sandbox_telemetry_parse — 2026-12-16 16:20:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3800256 lines=8291
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3705 |
| `process_role_sample` | 3705 |
| `store_fuse_start` | 871 |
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
| `chromeBrowserPssKb` | {'int': 3705} |
| `chromeGpuPssKb` | {'int': 3705} |
| `chromeOtherPssKb` | {'int': 3705} |
| `chromeProcesses` | {'int': 3705} |
| `chromeProfiles` | {'int': 3705} |
| `chromeRendererMaxPssKb` | {'int': 3705} |
| `chromeRendererPssKb` | {'int': 3705} |
| `chromeRenderers` | {'int': 3705} |
| `chromeTabs` | {'int': 3705} |
| `chromeTabsProbedProfiles` | {'int': 3705} |
| `chromeUtilityPssKb` | {'int': 3705} |
| `desktopPssKb` | {'int': 3705} |
| `hostPssKb` | {'int': 3705} |
| `kind` | {'str': 3705} |
| `memAvailableKb` | {'int': 3705} |
| `memTotalKb` | {'int': 3705} |
| `otherPssKb` | {'int': 3705} |
| `processes` | {'int': 3705} |
| `pssFallbackProcesses` | {'int': 3705} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3705} |
| `boundedLogPssKb` | {'int': 3705} |
| `boxNodeOtherPssKb` | {'int': 3705} |
| `cookiePersistPssKb` | {'int': 3705} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3705} |
| `execDaemonWindowProcesses` | {'int': 3705} |
| `execDaemonWindowPssKb` | {'int': 3705} |
| `kind` | {'str': 3705} |
| `playwrightServerPssKb` | {'int': 3705} |
| `playwrightWorkerPssKb` | {'int': 3705} |
| `sandHostPssKb` | {'int': 3705} |
| `sessionSyncPssKb` | {'int': 3705} |
| `supervisorPssKb` | {'int': 3705} |
| `uaGovernorPssKb` | {'int': 3705} |
| `unrecognizedNodeProcesses` | {'int': 3705} |
| `unrecognizedNodePssKb` | {'int': 3705} |
| `webBotAuthPssKb` | {'int': 3705} |
| `windowRouterPssKb` | {'int': 3705} |
| `xfcePanelPssKb` | {'int': 3705} |
| `xvfbPssKb` | {'int': 3705} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 871} |
| `kind` | {'str': 871} |
| `source` | {'str': 871} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3705 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
