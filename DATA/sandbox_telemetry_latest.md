# sandbox_telemetry_parse — 2026-12-18 11:12:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5746950 lines=12461
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5605 |
| `process_role_sample` | 5605 |
| `store_fuse_start` | 1241 |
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
| `chromeBrowserPssKb` | {'int': 5605} |
| `chromeGpuPssKb` | {'int': 5605} |
| `chromeOtherPssKb` | {'int': 5605} |
| `chromeProcesses` | {'int': 5605} |
| `chromeProfiles` | {'int': 5605} |
| `chromeRendererMaxPssKb` | {'int': 5605} |
| `chromeRendererPssKb` | {'int': 5605} |
| `chromeRenderers` | {'int': 5605} |
| `chromeTabs` | {'int': 5605} |
| `chromeTabsProbedProfiles` | {'int': 5605} |
| `chromeUtilityPssKb` | {'int': 5605} |
| `desktopPssKb` | {'int': 5605} |
| `hostPssKb` | {'int': 5605} |
| `kind` | {'str': 5605} |
| `memAvailableKb` | {'int': 5605} |
| `memTotalKb` | {'int': 5605} |
| `otherPssKb` | {'int': 5605} |
| `processes` | {'int': 5605} |
| `pssFallbackProcesses` | {'int': 5605} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5605} |
| `boundedLogPssKb` | {'int': 5605} |
| `boxNodeOtherPssKb` | {'int': 5605} |
| `cookiePersistPssKb` | {'int': 5605} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5605} |
| `execDaemonWindowProcesses` | {'int': 5605} |
| `execDaemonWindowPssKb` | {'int': 5605} |
| `kind` | {'str': 5605} |
| `playwrightServerPssKb` | {'int': 5605} |
| `playwrightWorkerPssKb` | {'int': 5605} |
| `sandHostPssKb` | {'int': 5605} |
| `sessionSyncPssKb` | {'int': 5605} |
| `supervisorPssKb` | {'int': 5605} |
| `uaGovernorPssKb` | {'int': 5605} |
| `unrecognizedNodeProcesses` | {'int': 5605} |
| `unrecognizedNodePssKb` | {'int': 5605} |
| `webBotAuthPssKb` | {'int': 5605} |
| `windowRouterPssKb` | {'int': 5605} |
| `xfcePanelPssKb` | {'int': 5605} |
| `xvfbPssKb` | {'int': 5605} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1241} |
| `kind` | {'str': 1241} |
| `source` | {'str': 1241} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5605 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
