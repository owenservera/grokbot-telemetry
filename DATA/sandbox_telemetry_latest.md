# sandbox_telemetry_parse — 2026-12-15 15:21:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2709632 lines=5945
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2643 |
| `process_role_sample` | 2643 |
| `store_fuse_start` | 651 |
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
| `chromeBrowserPssKb` | {'int': 2643} |
| `chromeGpuPssKb` | {'int': 2643} |
| `chromeOtherPssKb` | {'int': 2643} |
| `chromeProcesses` | {'int': 2643} |
| `chromeProfiles` | {'int': 2643} |
| `chromeRendererMaxPssKb` | {'int': 2643} |
| `chromeRendererPssKb` | {'int': 2643} |
| `chromeRenderers` | {'int': 2643} |
| `chromeTabs` | {'int': 2643} |
| `chromeTabsProbedProfiles` | {'int': 2643} |
| `chromeUtilityPssKb` | {'int': 2643} |
| `desktopPssKb` | {'int': 2643} |
| `hostPssKb` | {'int': 2643} |
| `kind` | {'str': 2643} |
| `memAvailableKb` | {'int': 2643} |
| `memTotalKb` | {'int': 2643} |
| `otherPssKb` | {'int': 2643} |
| `processes` | {'int': 2643} |
| `pssFallbackProcesses` | {'int': 2643} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2643} |
| `boundedLogPssKb` | {'int': 2643} |
| `boxNodeOtherPssKb` | {'int': 2643} |
| `cookiePersistPssKb` | {'int': 2643} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2643} |
| `execDaemonWindowProcesses` | {'int': 2643} |
| `execDaemonWindowPssKb` | {'int': 2643} |
| `kind` | {'str': 2643} |
| `playwrightServerPssKb` | {'int': 2643} |
| `playwrightWorkerPssKb` | {'int': 2643} |
| `sandHostPssKb` | {'int': 2643} |
| `sessionSyncPssKb` | {'int': 2643} |
| `supervisorPssKb` | {'int': 2643} |
| `uaGovernorPssKb` | {'int': 2643} |
| `unrecognizedNodeProcesses` | {'int': 2643} |
| `unrecognizedNodePssKb` | {'int': 2643} |
| `webBotAuthPssKb` | {'int': 2643} |
| `windowRouterPssKb` | {'int': 2643} |
| `xfcePanelPssKb` | {'int': 2643} |
| `xvfbPssKb` | {'int': 2643} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 651} |
| `kind` | {'str': 651} |
| `source` | {'str': 651} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2643 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
