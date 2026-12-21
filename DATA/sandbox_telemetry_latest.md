# sandbox_telemetry_parse — 2026-12-21 18:14:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6791366 lines=14728
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6626 |
| `process_role_sample` | 6626 |
| `store_fuse_start` | 1464 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6626} |
| `chromeGpuPssKb` | {'int': 6626} |
| `chromeOtherPssKb` | {'int': 6626} |
| `chromeProcesses` | {'int': 6626} |
| `chromeProfiles` | {'int': 6626} |
| `chromeRendererMaxPssKb` | {'int': 6626} |
| `chromeRendererPssKb` | {'int': 6626} |
| `chromeRenderers` | {'int': 6626} |
| `chromeTabs` | {'int': 6626} |
| `chromeTabsProbedProfiles` | {'int': 6626} |
| `chromeUtilityPssKb` | {'int': 6626} |
| `desktopPssKb` | {'int': 6626} |
| `hostPssKb` | {'int': 6626} |
| `kind` | {'str': 6626} |
| `memAvailableKb` | {'int': 6626} |
| `memTotalKb` | {'int': 6626} |
| `otherPssKb` | {'int': 6626} |
| `processes` | {'int': 6626} |
| `pssFallbackProcesses` | {'int': 6626} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6626} |
| `boundedLogPssKb` | {'int': 6626} |
| `boxNodeOtherPssKb` | {'int': 6626} |
| `cookiePersistPssKb` | {'int': 6626} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6626} |
| `execDaemonWindowProcesses` | {'int': 6626} |
| `execDaemonWindowPssKb` | {'int': 6626} |
| `kind` | {'str': 6626} |
| `playwrightServerPssKb` | {'int': 6626} |
| `playwrightWorkerPssKb` | {'int': 6626} |
| `sandHostPssKb` | {'int': 6626} |
| `sessionSyncPssKb` | {'int': 6626} |
| `supervisorPssKb` | {'int': 6626} |
| `uaGovernorPssKb` | {'int': 6626} |
| `unrecognizedNodeProcesses` | {'int': 6626} |
| `unrecognizedNodePssKb` | {'int': 6626} |
| `webBotAuthPssKb` | {'int': 6626} |
| `windowRouterPssKb` | {'int': 6626} |
| `xfcePanelPssKb` | {'int': 6626} |
| `xvfbPssKb` | {'int': 6626} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1464} |
| `kind` | {'str': 1464} |
| `source` | {'str': 1464} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6626 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
