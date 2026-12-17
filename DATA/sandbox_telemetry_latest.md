# sandbox_telemetry_parse — 2026-12-17 05:24:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4397356 lines=9569
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4287 |
| `process_role_sample` | 4287 |
| `store_fuse_start` | 985 |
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
| `chromeBrowserPssKb` | {'int': 4287} |
| `chromeGpuPssKb` | {'int': 4287} |
| `chromeOtherPssKb` | {'int': 4287} |
| `chromeProcesses` | {'int': 4287} |
| `chromeProfiles` | {'int': 4287} |
| `chromeRendererMaxPssKb` | {'int': 4287} |
| `chromeRendererPssKb` | {'int': 4287} |
| `chromeRenderers` | {'int': 4287} |
| `chromeTabs` | {'int': 4287} |
| `chromeTabsProbedProfiles` | {'int': 4287} |
| `chromeUtilityPssKb` | {'int': 4287} |
| `desktopPssKb` | {'int': 4287} |
| `hostPssKb` | {'int': 4287} |
| `kind` | {'str': 4287} |
| `memAvailableKb` | {'int': 4287} |
| `memTotalKb` | {'int': 4287} |
| `otherPssKb` | {'int': 4287} |
| `processes` | {'int': 4287} |
| `pssFallbackProcesses` | {'int': 4287} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4287} |
| `boundedLogPssKb` | {'int': 4287} |
| `boxNodeOtherPssKb` | {'int': 4287} |
| `cookiePersistPssKb` | {'int': 4287} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4287} |
| `execDaemonWindowProcesses` | {'int': 4287} |
| `execDaemonWindowPssKb` | {'int': 4287} |
| `kind` | {'str': 4287} |
| `playwrightServerPssKb` | {'int': 4287} |
| `playwrightWorkerPssKb` | {'int': 4287} |
| `sandHostPssKb` | {'int': 4287} |
| `sessionSyncPssKb` | {'int': 4287} |
| `supervisorPssKb` | {'int': 4287} |
| `uaGovernorPssKb` | {'int': 4287} |
| `unrecognizedNodeProcesses` | {'int': 4287} |
| `unrecognizedNodePssKb` | {'int': 4287} |
| `webBotAuthPssKb` | {'int': 4287} |
| `windowRouterPssKb` | {'int': 4287} |
| `xfcePanelPssKb` | {'int': 4287} |
| `xvfbPssKb` | {'int': 4287} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 985} |
| `kind` | {'str': 985} |
| `source` | {'str': 985} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4287 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
