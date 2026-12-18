# sandbox_telemetry_parse — 2026-12-18 10:52:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5734525 lines=12433
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5593 |
| `process_role_sample` | 5593 |
| `store_fuse_start` | 1237 |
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
| `chromeBrowserPssKb` | {'int': 5593} |
| `chromeGpuPssKb` | {'int': 5593} |
| `chromeOtherPssKb` | {'int': 5593} |
| `chromeProcesses` | {'int': 5593} |
| `chromeProfiles` | {'int': 5593} |
| `chromeRendererMaxPssKb` | {'int': 5593} |
| `chromeRendererPssKb` | {'int': 5593} |
| `chromeRenderers` | {'int': 5593} |
| `chromeTabs` | {'int': 5593} |
| `chromeTabsProbedProfiles` | {'int': 5593} |
| `chromeUtilityPssKb` | {'int': 5593} |
| `desktopPssKb` | {'int': 5593} |
| `hostPssKb` | {'int': 5593} |
| `kind` | {'str': 5593} |
| `memAvailableKb` | {'int': 5593} |
| `memTotalKb` | {'int': 5593} |
| `otherPssKb` | {'int': 5593} |
| `processes` | {'int': 5593} |
| `pssFallbackProcesses` | {'int': 5593} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5593} |
| `boundedLogPssKb` | {'int': 5593} |
| `boxNodeOtherPssKb` | {'int': 5593} |
| `cookiePersistPssKb` | {'int': 5593} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5593} |
| `execDaemonWindowProcesses` | {'int': 5593} |
| `execDaemonWindowPssKb` | {'int': 5593} |
| `kind` | {'str': 5593} |
| `playwrightServerPssKb` | {'int': 5593} |
| `playwrightWorkerPssKb` | {'int': 5593} |
| `sandHostPssKb` | {'int': 5593} |
| `sessionSyncPssKb` | {'int': 5593} |
| `supervisorPssKb` | {'int': 5593} |
| `uaGovernorPssKb` | {'int': 5593} |
| `unrecognizedNodeProcesses` | {'int': 5593} |
| `unrecognizedNodePssKb` | {'int': 5593} |
| `webBotAuthPssKb` | {'int': 5593} |
| `windowRouterPssKb` | {'int': 5593} |
| `xfcePanelPssKb` | {'int': 5593} |
| `xvfbPssKb` | {'int': 5593} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1237} |
| `kind` | {'str': 1237} |
| `source` | {'str': 1237} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5593 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
