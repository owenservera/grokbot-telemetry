# sandbox_telemetry_parse — 2026-12-14 21:49:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1950628 lines=4301
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1904 |
| `process_role_sample` | 1904 |
| `store_fuse_start` | 485 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1904} |
| `chromeGpuPssKb` | {'int': 1904} |
| `chromeOtherPssKb` | {'int': 1904} |
| `chromeProcesses` | {'int': 1904} |
| `chromeProfiles` | {'int': 1904} |
| `chromeRendererMaxPssKb` | {'int': 1904} |
| `chromeRendererPssKb` | {'int': 1904} |
| `chromeRenderers` | {'int': 1904} |
| `chromeTabs` | {'int': 1904} |
| `chromeTabsProbedProfiles` | {'int': 1904} |
| `chromeUtilityPssKb` | {'int': 1904} |
| `desktopPssKb` | {'int': 1904} |
| `hostPssKb` | {'int': 1904} |
| `kind` | {'str': 1904} |
| `memAvailableKb` | {'int': 1904} |
| `memTotalKb` | {'int': 1904} |
| `otherPssKb` | {'int': 1904} |
| `processes` | {'int': 1904} |
| `pssFallbackProcesses` | {'int': 1904} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1904} |
| `boundedLogPssKb` | {'int': 1904} |
| `boxNodeOtherPssKb` | {'int': 1904} |
| `cookiePersistPssKb` | {'int': 1904} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1904} |
| `execDaemonWindowProcesses` | {'int': 1904} |
| `execDaemonWindowPssKb` | {'int': 1904} |
| `kind` | {'str': 1904} |
| `playwrightServerPssKb` | {'int': 1904} |
| `playwrightWorkerPssKb` | {'int': 1904} |
| `sandHostPssKb` | {'int': 1904} |
| `sessionSyncPssKb` | {'int': 1904} |
| `supervisorPssKb` | {'int': 1904} |
| `uaGovernorPssKb` | {'int': 1904} |
| `unrecognizedNodeProcesses` | {'int': 1904} |
| `unrecognizedNodePssKb` | {'int': 1904} |
| `webBotAuthPssKb` | {'int': 1904} |
| `windowRouterPssKb` | {'int': 1904} |
| `xfcePanelPssKb` | {'int': 1904} |
| `xvfbPssKb` | {'int': 1904} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 485} |
| `kind` | {'str': 485} |
| `source` | {'str': 485} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1904 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
