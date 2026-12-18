# sandbox_telemetry_parse — 2026-12-18 10:31:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5718224 lines=12399
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5577 |
| `process_role_sample` | 5577 |
| `store_fuse_start` | 1235 |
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
| `chromeBrowserPssKb` | {'int': 5577} |
| `chromeGpuPssKb` | {'int': 5577} |
| `chromeOtherPssKb` | {'int': 5577} |
| `chromeProcesses` | {'int': 5577} |
| `chromeProfiles` | {'int': 5577} |
| `chromeRendererMaxPssKb` | {'int': 5577} |
| `chromeRendererPssKb` | {'int': 5577} |
| `chromeRenderers` | {'int': 5577} |
| `chromeTabs` | {'int': 5577} |
| `chromeTabsProbedProfiles` | {'int': 5577} |
| `chromeUtilityPssKb` | {'int': 5577} |
| `desktopPssKb` | {'int': 5577} |
| `hostPssKb` | {'int': 5577} |
| `kind` | {'str': 5577} |
| `memAvailableKb` | {'int': 5577} |
| `memTotalKb` | {'int': 5577} |
| `otherPssKb` | {'int': 5577} |
| `processes` | {'int': 5577} |
| `pssFallbackProcesses` | {'int': 5577} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5577} |
| `boundedLogPssKb` | {'int': 5577} |
| `boxNodeOtherPssKb` | {'int': 5577} |
| `cookiePersistPssKb` | {'int': 5577} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5577} |
| `execDaemonWindowProcesses` | {'int': 5577} |
| `execDaemonWindowPssKb` | {'int': 5577} |
| `kind` | {'str': 5577} |
| `playwrightServerPssKb` | {'int': 5577} |
| `playwrightWorkerPssKb` | {'int': 5577} |
| `sandHostPssKb` | {'int': 5577} |
| `sessionSyncPssKb` | {'int': 5577} |
| `supervisorPssKb` | {'int': 5577} |
| `uaGovernorPssKb` | {'int': 5577} |
| `unrecognizedNodeProcesses` | {'int': 5577} |
| `unrecognizedNodePssKb` | {'int': 5577} |
| `webBotAuthPssKb` | {'int': 5577} |
| `windowRouterPssKb` | {'int': 5577} |
| `xfcePanelPssKb` | {'int': 5577} |
| `xvfbPssKb` | {'int': 5577} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1235} |
| `kind` | {'str': 1235} |
| `source` | {'str': 1235} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5577 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
