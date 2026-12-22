# sandbox_telemetry_parse — 2026-12-22 18:05:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7782760 lines=16882
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7593 |
| `process_role_sample` | 7593 |
| `store_fuse_start` | 1684 |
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
| `chromeBrowserPssKb` | {'int': 7593} |
| `chromeGpuPssKb` | {'int': 7593} |
| `chromeOtherPssKb` | {'int': 7593} |
| `chromeProcesses` | {'int': 7593} |
| `chromeProfiles` | {'int': 7593} |
| `chromeRendererMaxPssKb` | {'int': 7593} |
| `chromeRendererPssKb` | {'int': 7593} |
| `chromeRenderers` | {'int': 7593} |
| `chromeTabs` | {'int': 7593} |
| `chromeTabsProbedProfiles` | {'int': 7593} |
| `chromeUtilityPssKb` | {'int': 7593} |
| `desktopPssKb` | {'int': 7593} |
| `hostPssKb` | {'int': 7593} |
| `kind` | {'str': 7593} |
| `memAvailableKb` | {'int': 7593} |
| `memTotalKb` | {'int': 7593} |
| `otherPssKb` | {'int': 7593} |
| `processes` | {'int': 7593} |
| `pssFallbackProcesses` | {'int': 7593} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7593} |
| `boundedLogPssKb` | {'int': 7593} |
| `boxNodeOtherPssKb` | {'int': 7593} |
| `cookiePersistPssKb` | {'int': 7593} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7593} |
| `execDaemonWindowProcesses` | {'int': 7593} |
| `execDaemonWindowPssKb` | {'int': 7593} |
| `kind` | {'str': 7593} |
| `playwrightServerPssKb` | {'int': 7593} |
| `playwrightWorkerPssKb` | {'int': 7593} |
| `sandHostPssKb` | {'int': 7593} |
| `sessionSyncPssKb` | {'int': 7593} |
| `supervisorPssKb` | {'int': 7593} |
| `uaGovernorPssKb` | {'int': 7593} |
| `unrecognizedNodeProcesses` | {'int': 7593} |
| `unrecognizedNodePssKb` | {'int': 7593} |
| `webBotAuthPssKb` | {'int': 7593} |
| `windowRouterPssKb` | {'int': 7593} |
| `xfcePanelPssKb` | {'int': 7593} |
| `xvfbPssKb` | {'int': 7593} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1684} |
| `kind` | {'str': 1684} |
| `source` | {'str': 1684} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7593 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
