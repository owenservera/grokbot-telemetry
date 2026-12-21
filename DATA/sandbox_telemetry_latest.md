# sandbox_telemetry_parse — 2026-12-21 15:24:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6667020 lines=14464
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6504 |
| `process_role_sample` | 6504 |
| `store_fuse_start` | 1444 |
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
| `chromeBrowserPssKb` | {'int': 6504} |
| `chromeGpuPssKb` | {'int': 6504} |
| `chromeOtherPssKb` | {'int': 6504} |
| `chromeProcesses` | {'int': 6504} |
| `chromeProfiles` | {'int': 6504} |
| `chromeRendererMaxPssKb` | {'int': 6504} |
| `chromeRendererPssKb` | {'int': 6504} |
| `chromeRenderers` | {'int': 6504} |
| `chromeTabs` | {'int': 6504} |
| `chromeTabsProbedProfiles` | {'int': 6504} |
| `chromeUtilityPssKb` | {'int': 6504} |
| `desktopPssKb` | {'int': 6504} |
| `hostPssKb` | {'int': 6504} |
| `kind` | {'str': 6504} |
| `memAvailableKb` | {'int': 6504} |
| `memTotalKb` | {'int': 6504} |
| `otherPssKb` | {'int': 6504} |
| `processes` | {'int': 6504} |
| `pssFallbackProcesses` | {'int': 6504} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6504} |
| `boundedLogPssKb` | {'int': 6504} |
| `boxNodeOtherPssKb` | {'int': 6504} |
| `cookiePersistPssKb` | {'int': 6504} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6504} |
| `execDaemonWindowProcesses` | {'int': 6504} |
| `execDaemonWindowPssKb` | {'int': 6504} |
| `kind` | {'str': 6504} |
| `playwrightServerPssKb` | {'int': 6504} |
| `playwrightWorkerPssKb` | {'int': 6504} |
| `sandHostPssKb` | {'int': 6504} |
| `sessionSyncPssKb` | {'int': 6504} |
| `supervisorPssKb` | {'int': 6504} |
| `uaGovernorPssKb` | {'int': 6504} |
| `unrecognizedNodeProcesses` | {'int': 6504} |
| `unrecognizedNodePssKb` | {'int': 6504} |
| `webBotAuthPssKb` | {'int': 6504} |
| `windowRouterPssKb` | {'int': 6504} |
| `xfcePanelPssKb` | {'int': 6504} |
| `xvfbPssKb` | {'int': 6504} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1444} |
| `kind` | {'str': 1444} |
| `source` | {'str': 1444} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6504 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
