# sandbox_telemetry_parse — 2026-12-15 22:32:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3030872 lines=6634
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2956 |
| `process_role_sample` | 2956 |
| `store_fuse_start` | 712 |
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
| `chromeBrowserPssKb` | {'int': 2956} |
| `chromeGpuPssKb` | {'int': 2956} |
| `chromeOtherPssKb` | {'int': 2956} |
| `chromeProcesses` | {'int': 2956} |
| `chromeProfiles` | {'int': 2956} |
| `chromeRendererMaxPssKb` | {'int': 2956} |
| `chromeRendererPssKb` | {'int': 2956} |
| `chromeRenderers` | {'int': 2956} |
| `chromeTabs` | {'int': 2956} |
| `chromeTabsProbedProfiles` | {'int': 2956} |
| `chromeUtilityPssKb` | {'int': 2956} |
| `desktopPssKb` | {'int': 2956} |
| `hostPssKb` | {'int': 2956} |
| `kind` | {'str': 2956} |
| `memAvailableKb` | {'int': 2956} |
| `memTotalKb` | {'int': 2956} |
| `otherPssKb` | {'int': 2956} |
| `processes` | {'int': 2956} |
| `pssFallbackProcesses` | {'int': 2956} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2956} |
| `boundedLogPssKb` | {'int': 2956} |
| `boxNodeOtherPssKb` | {'int': 2956} |
| `cookiePersistPssKb` | {'int': 2956} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2956} |
| `execDaemonWindowProcesses` | {'int': 2956} |
| `execDaemonWindowPssKb` | {'int': 2956} |
| `kind` | {'str': 2956} |
| `playwrightServerPssKb` | {'int': 2956} |
| `playwrightWorkerPssKb` | {'int': 2956} |
| `sandHostPssKb` | {'int': 2956} |
| `sessionSyncPssKb` | {'int': 2956} |
| `supervisorPssKb` | {'int': 2956} |
| `uaGovernorPssKb` | {'int': 2956} |
| `unrecognizedNodeProcesses` | {'int': 2956} |
| `unrecognizedNodePssKb` | {'int': 2956} |
| `webBotAuthPssKb` | {'int': 2956} |
| `windowRouterPssKb` | {'int': 2956} |
| `xfcePanelPssKb` | {'int': 2956} |
| `xvfbPssKb` | {'int': 2956} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 712} |
| `kind` | {'str': 712} |
| `source` | {'str': 712} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2956 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
