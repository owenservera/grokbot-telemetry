# sandbox_telemetry_parse — 2026-12-17 10:47:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4653314 lines=10111
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4537 |
| `process_role_sample` | 4537 |
| `store_fuse_start` | 1027 |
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
| `chromeBrowserPssKb` | {'int': 4537} |
| `chromeGpuPssKb` | {'int': 4537} |
| `chromeOtherPssKb` | {'int': 4537} |
| `chromeProcesses` | {'int': 4537} |
| `chromeProfiles` | {'int': 4537} |
| `chromeRendererMaxPssKb` | {'int': 4537} |
| `chromeRendererPssKb` | {'int': 4537} |
| `chromeRenderers` | {'int': 4537} |
| `chromeTabs` | {'int': 4537} |
| `chromeTabsProbedProfiles` | {'int': 4537} |
| `chromeUtilityPssKb` | {'int': 4537} |
| `desktopPssKb` | {'int': 4537} |
| `hostPssKb` | {'int': 4537} |
| `kind` | {'str': 4537} |
| `memAvailableKb` | {'int': 4537} |
| `memTotalKb` | {'int': 4537} |
| `otherPssKb` | {'int': 4537} |
| `processes` | {'int': 4537} |
| `pssFallbackProcesses` | {'int': 4537} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4537} |
| `boundedLogPssKb` | {'int': 4537} |
| `boxNodeOtherPssKb` | {'int': 4537} |
| `cookiePersistPssKb` | {'int': 4537} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4537} |
| `execDaemonWindowProcesses` | {'int': 4537} |
| `execDaemonWindowPssKb` | {'int': 4537} |
| `kind` | {'str': 4537} |
| `playwrightServerPssKb` | {'int': 4537} |
| `playwrightWorkerPssKb` | {'int': 4537} |
| `sandHostPssKb` | {'int': 4537} |
| `sessionSyncPssKb` | {'int': 4537} |
| `supervisorPssKb` | {'int': 4537} |
| `uaGovernorPssKb` | {'int': 4537} |
| `unrecognizedNodeProcesses` | {'int': 4537} |
| `unrecognizedNodePssKb` | {'int': 4537} |
| `webBotAuthPssKb` | {'int': 4537} |
| `windowRouterPssKb` | {'int': 4537} |
| `xfcePanelPssKb` | {'int': 4537} |
| `xvfbPssKb` | {'int': 4537} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1027} |
| `kind` | {'str': 1027} |
| `source` | {'str': 1027} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4537 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
