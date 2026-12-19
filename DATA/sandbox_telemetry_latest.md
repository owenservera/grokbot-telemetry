# sandbox_telemetry_parse — 2026-12-19 06:22:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6546098 lines=14204
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6386 |
| `process_role_sample` | 6386 |
| `store_fuse_start` | 1422 |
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
| `chromeBrowserPssKb` | {'int': 6386} |
| `chromeGpuPssKb` | {'int': 6386} |
| `chromeOtherPssKb` | {'int': 6386} |
| `chromeProcesses` | {'int': 6386} |
| `chromeProfiles` | {'int': 6386} |
| `chromeRendererMaxPssKb` | {'int': 6386} |
| `chromeRendererPssKb` | {'int': 6386} |
| `chromeRenderers` | {'int': 6386} |
| `chromeTabs` | {'int': 6386} |
| `chromeTabsProbedProfiles` | {'int': 6386} |
| `chromeUtilityPssKb` | {'int': 6386} |
| `desktopPssKb` | {'int': 6386} |
| `hostPssKb` | {'int': 6386} |
| `kind` | {'str': 6386} |
| `memAvailableKb` | {'int': 6386} |
| `memTotalKb` | {'int': 6386} |
| `otherPssKb` | {'int': 6386} |
| `processes` | {'int': 6386} |
| `pssFallbackProcesses` | {'int': 6386} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6386} |
| `boundedLogPssKb` | {'int': 6386} |
| `boxNodeOtherPssKb` | {'int': 6386} |
| `cookiePersistPssKb` | {'int': 6386} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6386} |
| `execDaemonWindowProcesses` | {'int': 6386} |
| `execDaemonWindowPssKb` | {'int': 6386} |
| `kind` | {'str': 6386} |
| `playwrightServerPssKb` | {'int': 6386} |
| `playwrightWorkerPssKb` | {'int': 6386} |
| `sandHostPssKb` | {'int': 6386} |
| `sessionSyncPssKb` | {'int': 6386} |
| `supervisorPssKb` | {'int': 6386} |
| `uaGovernorPssKb` | {'int': 6386} |
| `unrecognizedNodeProcesses` | {'int': 6386} |
| `unrecognizedNodePssKb` | {'int': 6386} |
| `webBotAuthPssKb` | {'int': 6386} |
| `windowRouterPssKb` | {'int': 6386} |
| `xfcePanelPssKb` | {'int': 6386} |
| `xvfbPssKb` | {'int': 6386} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1422} |
| `kind` | {'str': 1422} |
| `source` | {'str': 1422} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6386 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
