# sandbox_telemetry_parse — 2026-12-16 02:33:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3199996 lines=7006
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3120 |
| `process_role_sample` | 3120 |
| `store_fuse_start` | 756 |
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
| `chromeBrowserPssKb` | {'int': 3120} |
| `chromeGpuPssKb` | {'int': 3120} |
| `chromeOtherPssKb` | {'int': 3120} |
| `chromeProcesses` | {'int': 3120} |
| `chromeProfiles` | {'int': 3120} |
| `chromeRendererMaxPssKb` | {'int': 3120} |
| `chromeRendererPssKb` | {'int': 3120} |
| `chromeRenderers` | {'int': 3120} |
| `chromeTabs` | {'int': 3120} |
| `chromeTabsProbedProfiles` | {'int': 3120} |
| `chromeUtilityPssKb` | {'int': 3120} |
| `desktopPssKb` | {'int': 3120} |
| `hostPssKb` | {'int': 3120} |
| `kind` | {'str': 3120} |
| `memAvailableKb` | {'int': 3120} |
| `memTotalKb` | {'int': 3120} |
| `otherPssKb` | {'int': 3120} |
| `processes` | {'int': 3120} |
| `pssFallbackProcesses` | {'int': 3120} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3120} |
| `boundedLogPssKb` | {'int': 3120} |
| `boxNodeOtherPssKb` | {'int': 3120} |
| `cookiePersistPssKb` | {'int': 3120} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3120} |
| `execDaemonWindowProcesses` | {'int': 3120} |
| `execDaemonWindowPssKb` | {'int': 3120} |
| `kind` | {'str': 3120} |
| `playwrightServerPssKb` | {'int': 3120} |
| `playwrightWorkerPssKb` | {'int': 3120} |
| `sandHostPssKb` | {'int': 3120} |
| `sessionSyncPssKb` | {'int': 3120} |
| `supervisorPssKb` | {'int': 3120} |
| `uaGovernorPssKb` | {'int': 3120} |
| `unrecognizedNodeProcesses` | {'int': 3120} |
| `unrecognizedNodePssKb` | {'int': 3120} |
| `webBotAuthPssKb` | {'int': 3120} |
| `windowRouterPssKb` | {'int': 3120} |
| `xfcePanelPssKb` | {'int': 3120} |
| `xvfbPssKb` | {'int': 3120} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 756} |
| `kind` | {'str': 756} |
| `source` | {'str': 756} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3120 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
