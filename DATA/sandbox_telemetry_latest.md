# sandbox_telemetry_parse — 2026-12-19 04:19:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6457181 lines=14011
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6299 |
| `process_role_sample` | 6299 |
| `store_fuse_start` | 1403 |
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
| `chromeBrowserPssKb` | {'int': 6299} |
| `chromeGpuPssKb` | {'int': 6299} |
| `chromeOtherPssKb` | {'int': 6299} |
| `chromeProcesses` | {'int': 6299} |
| `chromeProfiles` | {'int': 6299} |
| `chromeRendererMaxPssKb` | {'int': 6299} |
| `chromeRendererPssKb` | {'int': 6299} |
| `chromeRenderers` | {'int': 6299} |
| `chromeTabs` | {'int': 6299} |
| `chromeTabsProbedProfiles` | {'int': 6299} |
| `chromeUtilityPssKb` | {'int': 6299} |
| `desktopPssKb` | {'int': 6299} |
| `hostPssKb` | {'int': 6299} |
| `kind` | {'str': 6299} |
| `memAvailableKb` | {'int': 6299} |
| `memTotalKb` | {'int': 6299} |
| `otherPssKb` | {'int': 6299} |
| `processes` | {'int': 6299} |
| `pssFallbackProcesses` | {'int': 6299} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6299} |
| `boundedLogPssKb` | {'int': 6299} |
| `boxNodeOtherPssKb` | {'int': 6299} |
| `cookiePersistPssKb` | {'int': 6299} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6299} |
| `execDaemonWindowProcesses` | {'int': 6299} |
| `execDaemonWindowPssKb` | {'int': 6299} |
| `kind` | {'str': 6299} |
| `playwrightServerPssKb` | {'int': 6299} |
| `playwrightWorkerPssKb` | {'int': 6299} |
| `sandHostPssKb` | {'int': 6299} |
| `sessionSyncPssKb` | {'int': 6299} |
| `supervisorPssKb` | {'int': 6299} |
| `uaGovernorPssKb` | {'int': 6299} |
| `unrecognizedNodeProcesses` | {'int': 6299} |
| `unrecognizedNodePssKb` | {'int': 6299} |
| `webBotAuthPssKb` | {'int': 6299} |
| `windowRouterPssKb` | {'int': 6299} |
| `xfcePanelPssKb` | {'int': 6299} |
| `xvfbPssKb` | {'int': 6299} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1403} |
| `kind` | {'str': 1403} |
| `source` | {'str': 1403} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6299 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
