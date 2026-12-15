# sandbox_telemetry_parse — 2026-12-15 21:20:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2977593 lines=6521
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2904 |
| `process_role_sample` | 2904 |
| `store_fuse_start` | 703 |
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
| `chromeBrowserPssKb` | {'int': 2904} |
| `chromeGpuPssKb` | {'int': 2904} |
| `chromeOtherPssKb` | {'int': 2904} |
| `chromeProcesses` | {'int': 2904} |
| `chromeProfiles` | {'int': 2904} |
| `chromeRendererMaxPssKb` | {'int': 2904} |
| `chromeRendererPssKb` | {'int': 2904} |
| `chromeRenderers` | {'int': 2904} |
| `chromeTabs` | {'int': 2904} |
| `chromeTabsProbedProfiles` | {'int': 2904} |
| `chromeUtilityPssKb` | {'int': 2904} |
| `desktopPssKb` | {'int': 2904} |
| `hostPssKb` | {'int': 2904} |
| `kind` | {'str': 2904} |
| `memAvailableKb` | {'int': 2904} |
| `memTotalKb` | {'int': 2904} |
| `otherPssKb` | {'int': 2904} |
| `processes` | {'int': 2904} |
| `pssFallbackProcesses` | {'int': 2904} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2904} |
| `boundedLogPssKb` | {'int': 2904} |
| `boxNodeOtherPssKb` | {'int': 2904} |
| `cookiePersistPssKb` | {'int': 2904} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2904} |
| `execDaemonWindowProcesses` | {'int': 2904} |
| `execDaemonWindowPssKb` | {'int': 2904} |
| `kind` | {'str': 2904} |
| `playwrightServerPssKb` | {'int': 2904} |
| `playwrightWorkerPssKb` | {'int': 2904} |
| `sandHostPssKb` | {'int': 2904} |
| `sessionSyncPssKb` | {'int': 2904} |
| `supervisorPssKb` | {'int': 2904} |
| `uaGovernorPssKb` | {'int': 2904} |
| `unrecognizedNodeProcesses` | {'int': 2904} |
| `unrecognizedNodePssKb` | {'int': 2904} |
| `webBotAuthPssKb` | {'int': 2904} |
| `windowRouterPssKb` | {'int': 2904} |
| `xfcePanelPssKb` | {'int': 2904} |
| `xvfbPssKb` | {'int': 2904} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 703} |
| `kind` | {'str': 703} |
| `source` | {'str': 703} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2904 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
