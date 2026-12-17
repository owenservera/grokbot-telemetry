# sandbox_telemetry_parse — 2026-12-17 02:41:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4282958 lines=9318
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4176 |
| `process_role_sample` | 4176 |
| `store_fuse_start` | 956 |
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
| `chromeBrowserPssKb` | {'int': 4176} |
| `chromeGpuPssKb` | {'int': 4176} |
| `chromeOtherPssKb` | {'int': 4176} |
| `chromeProcesses` | {'int': 4176} |
| `chromeProfiles` | {'int': 4176} |
| `chromeRendererMaxPssKb` | {'int': 4176} |
| `chromeRendererPssKb` | {'int': 4176} |
| `chromeRenderers` | {'int': 4176} |
| `chromeTabs` | {'int': 4176} |
| `chromeTabsProbedProfiles` | {'int': 4176} |
| `chromeUtilityPssKb` | {'int': 4176} |
| `desktopPssKb` | {'int': 4176} |
| `hostPssKb` | {'int': 4176} |
| `kind` | {'str': 4176} |
| `memAvailableKb` | {'int': 4176} |
| `memTotalKb` | {'int': 4176} |
| `otherPssKb` | {'int': 4176} |
| `processes` | {'int': 4176} |
| `pssFallbackProcesses` | {'int': 4176} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4176} |
| `boundedLogPssKb` | {'int': 4176} |
| `boxNodeOtherPssKb` | {'int': 4176} |
| `cookiePersistPssKb` | {'int': 4176} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4176} |
| `execDaemonWindowProcesses` | {'int': 4176} |
| `execDaemonWindowPssKb` | {'int': 4176} |
| `kind` | {'str': 4176} |
| `playwrightServerPssKb` | {'int': 4176} |
| `playwrightWorkerPssKb` | {'int': 4176} |
| `sandHostPssKb` | {'int': 4176} |
| `sessionSyncPssKb` | {'int': 4176} |
| `supervisorPssKb` | {'int': 4176} |
| `uaGovernorPssKb` | {'int': 4176} |
| `unrecognizedNodeProcesses` | {'int': 4176} |
| `unrecognizedNodePssKb` | {'int': 4176} |
| `webBotAuthPssKb` | {'int': 4176} |
| `windowRouterPssKb` | {'int': 4176} |
| `xfcePanelPssKb` | {'int': 4176} |
| `xvfbPssKb` | {'int': 4176} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 956} |
| `kind` | {'str': 956} |
| `source` | {'str': 956} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4176 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
