# sandbox_telemetry_parse — 2026-12-17 10:04:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4623685 lines=10049
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4508 |
| `process_role_sample` | 4508 |
| `store_fuse_start` | 1023 |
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
| `chromeBrowserPssKb` | {'int': 4508} |
| `chromeGpuPssKb` | {'int': 4508} |
| `chromeOtherPssKb` | {'int': 4508} |
| `chromeProcesses` | {'int': 4508} |
| `chromeProfiles` | {'int': 4508} |
| `chromeRendererMaxPssKb` | {'int': 4508} |
| `chromeRendererPssKb` | {'int': 4508} |
| `chromeRenderers` | {'int': 4508} |
| `chromeTabs` | {'int': 4508} |
| `chromeTabsProbedProfiles` | {'int': 4508} |
| `chromeUtilityPssKb` | {'int': 4508} |
| `desktopPssKb` | {'int': 4508} |
| `hostPssKb` | {'int': 4508} |
| `kind` | {'str': 4508} |
| `memAvailableKb` | {'int': 4508} |
| `memTotalKb` | {'int': 4508} |
| `otherPssKb` | {'int': 4508} |
| `processes` | {'int': 4508} |
| `pssFallbackProcesses` | {'int': 4508} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4508} |
| `boundedLogPssKb` | {'int': 4508} |
| `boxNodeOtherPssKb` | {'int': 4508} |
| `cookiePersistPssKb` | {'int': 4508} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4508} |
| `execDaemonWindowProcesses` | {'int': 4508} |
| `execDaemonWindowPssKb` | {'int': 4508} |
| `kind` | {'str': 4508} |
| `playwrightServerPssKb` | {'int': 4508} |
| `playwrightWorkerPssKb` | {'int': 4508} |
| `sandHostPssKb` | {'int': 4508} |
| `sessionSyncPssKb` | {'int': 4508} |
| `supervisorPssKb` | {'int': 4508} |
| `uaGovernorPssKb` | {'int': 4508} |
| `unrecognizedNodeProcesses` | {'int': 4508} |
| `unrecognizedNodePssKb` | {'int': 4508} |
| `webBotAuthPssKb` | {'int': 4508} |
| `windowRouterPssKb` | {'int': 4508} |
| `xfcePanelPssKb` | {'int': 4508} |
| `xvfbPssKb` | {'int': 4508} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1023} |
| `kind` | {'str': 1023} |
| `source` | {'str': 1023} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4508 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
