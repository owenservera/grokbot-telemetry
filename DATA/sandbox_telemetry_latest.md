# sandbox_telemetry_parse — 2026-12-22 10:48:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7487544 lines=16241
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7306 |
| `process_role_sample` | 7306 |
| `store_fuse_start` | 1617 |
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
| `chromeBrowserPssKb` | {'int': 7306} |
| `chromeGpuPssKb` | {'int': 7306} |
| `chromeOtherPssKb` | {'int': 7306} |
| `chromeProcesses` | {'int': 7306} |
| `chromeProfiles` | {'int': 7306} |
| `chromeRendererMaxPssKb` | {'int': 7306} |
| `chromeRendererPssKb` | {'int': 7306} |
| `chromeRenderers` | {'int': 7306} |
| `chromeTabs` | {'int': 7306} |
| `chromeTabsProbedProfiles` | {'int': 7306} |
| `chromeUtilityPssKb` | {'int': 7306} |
| `desktopPssKb` | {'int': 7306} |
| `hostPssKb` | {'int': 7306} |
| `kind` | {'str': 7306} |
| `memAvailableKb` | {'int': 7306} |
| `memTotalKb` | {'int': 7306} |
| `otherPssKb` | {'int': 7306} |
| `processes` | {'int': 7306} |
| `pssFallbackProcesses` | {'int': 7306} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7306} |
| `boundedLogPssKb` | {'int': 7306} |
| `boxNodeOtherPssKb` | {'int': 7306} |
| `cookiePersistPssKb` | {'int': 7306} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7306} |
| `execDaemonWindowProcesses` | {'int': 7306} |
| `execDaemonWindowPssKb` | {'int': 7306} |
| `kind` | {'str': 7306} |
| `playwrightServerPssKb` | {'int': 7306} |
| `playwrightWorkerPssKb` | {'int': 7306} |
| `sandHostPssKb` | {'int': 7306} |
| `sessionSyncPssKb` | {'int': 7306} |
| `supervisorPssKb` | {'int': 7306} |
| `uaGovernorPssKb` | {'int': 7306} |
| `unrecognizedNodeProcesses` | {'int': 7306} |
| `unrecognizedNodePssKb` | {'int': 7306} |
| `webBotAuthPssKb` | {'int': 7306} |
| `windowRouterPssKb` | {'int': 7306} |
| `xfcePanelPssKb` | {'int': 7306} |
| `xvfbPssKb` | {'int': 7306} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1617} |
| `kind` | {'str': 1617} |
| `source` | {'str': 1617} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7306 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
