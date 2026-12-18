# sandbox_telemetry_parse — 2026-12-18 22:09:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6188560 lines=13430
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6036 |
| `process_role_sample` | 6036 |
| `store_fuse_start` | 1348 |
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
| `chromeBrowserPssKb` | {'int': 6036} |
| `chromeGpuPssKb` | {'int': 6036} |
| `chromeOtherPssKb` | {'int': 6036} |
| `chromeProcesses` | {'int': 6036} |
| `chromeProfiles` | {'int': 6036} |
| `chromeRendererMaxPssKb` | {'int': 6036} |
| `chromeRendererPssKb` | {'int': 6036} |
| `chromeRenderers` | {'int': 6036} |
| `chromeTabs` | {'int': 6036} |
| `chromeTabsProbedProfiles` | {'int': 6036} |
| `chromeUtilityPssKb` | {'int': 6036} |
| `desktopPssKb` | {'int': 6036} |
| `hostPssKb` | {'int': 6036} |
| `kind` | {'str': 6036} |
| `memAvailableKb` | {'int': 6036} |
| `memTotalKb` | {'int': 6036} |
| `otherPssKb` | {'int': 6036} |
| `processes` | {'int': 6036} |
| `pssFallbackProcesses` | {'int': 6036} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6036} |
| `boundedLogPssKb` | {'int': 6036} |
| `boxNodeOtherPssKb` | {'int': 6036} |
| `cookiePersistPssKb` | {'int': 6036} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6036} |
| `execDaemonWindowProcesses` | {'int': 6036} |
| `execDaemonWindowPssKb` | {'int': 6036} |
| `kind` | {'str': 6036} |
| `playwrightServerPssKb` | {'int': 6036} |
| `playwrightWorkerPssKb` | {'int': 6036} |
| `sandHostPssKb` | {'int': 6036} |
| `sessionSyncPssKb` | {'int': 6036} |
| `supervisorPssKb` | {'int': 6036} |
| `uaGovernorPssKb` | {'int': 6036} |
| `unrecognizedNodeProcesses` | {'int': 6036} |
| `unrecognizedNodePssKb` | {'int': 6036} |
| `webBotAuthPssKb` | {'int': 6036} |
| `windowRouterPssKb` | {'int': 6036} |
| `xfcePanelPssKb` | {'int': 6036} |
| `xvfbPssKb` | {'int': 6036} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1348} |
| `kind` | {'str': 1348} |
| `source` | {'str': 1348} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6036 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
