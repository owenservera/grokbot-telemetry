# sandbox_telemetry_parse — 2026-12-18 11:34:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5766363 lines=12503
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5624 |
| `process_role_sample` | 5624 |
| `store_fuse_start` | 1245 |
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
| `chromeBrowserPssKb` | {'int': 5624} |
| `chromeGpuPssKb` | {'int': 5624} |
| `chromeOtherPssKb` | {'int': 5624} |
| `chromeProcesses` | {'int': 5624} |
| `chromeProfiles` | {'int': 5624} |
| `chromeRendererMaxPssKb` | {'int': 5624} |
| `chromeRendererPssKb` | {'int': 5624} |
| `chromeRenderers` | {'int': 5624} |
| `chromeTabs` | {'int': 5624} |
| `chromeTabsProbedProfiles` | {'int': 5624} |
| `chromeUtilityPssKb` | {'int': 5624} |
| `desktopPssKb` | {'int': 5624} |
| `hostPssKb` | {'int': 5624} |
| `kind` | {'str': 5624} |
| `memAvailableKb` | {'int': 5624} |
| `memTotalKb` | {'int': 5624} |
| `otherPssKb` | {'int': 5624} |
| `processes` | {'int': 5624} |
| `pssFallbackProcesses` | {'int': 5624} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5624} |
| `boundedLogPssKb` | {'int': 5624} |
| `boxNodeOtherPssKb` | {'int': 5624} |
| `cookiePersistPssKb` | {'int': 5624} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5624} |
| `execDaemonWindowProcesses` | {'int': 5624} |
| `execDaemonWindowPssKb` | {'int': 5624} |
| `kind` | {'str': 5624} |
| `playwrightServerPssKb` | {'int': 5624} |
| `playwrightWorkerPssKb` | {'int': 5624} |
| `sandHostPssKb` | {'int': 5624} |
| `sessionSyncPssKb` | {'int': 5624} |
| `supervisorPssKb` | {'int': 5624} |
| `uaGovernorPssKb` | {'int': 5624} |
| `unrecognizedNodeProcesses` | {'int': 5624} |
| `unrecognizedNodePssKb` | {'int': 5624} |
| `webBotAuthPssKb` | {'int': 5624} |
| `windowRouterPssKb` | {'int': 5624} |
| `xfcePanelPssKb` | {'int': 5624} |
| `xvfbPssKb` | {'int': 5624} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1245} |
| `kind` | {'str': 1245} |
| `source` | {'str': 1245} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5624 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
