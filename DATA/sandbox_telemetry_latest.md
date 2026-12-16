# sandbox_telemetry_parse — 2026-12-16 20:58:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4016125 lines=8746
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3916 |
| `process_role_sample` | 3916 |
| `store_fuse_start` | 904 |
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
| `chromeBrowserPssKb` | {'int': 3916} |
| `chromeGpuPssKb` | {'int': 3916} |
| `chromeOtherPssKb` | {'int': 3916} |
| `chromeProcesses` | {'int': 3916} |
| `chromeProfiles` | {'int': 3916} |
| `chromeRendererMaxPssKb` | {'int': 3916} |
| `chromeRendererPssKb` | {'int': 3916} |
| `chromeRenderers` | {'int': 3916} |
| `chromeTabs` | {'int': 3916} |
| `chromeTabsProbedProfiles` | {'int': 3916} |
| `chromeUtilityPssKb` | {'int': 3916} |
| `desktopPssKb` | {'int': 3916} |
| `hostPssKb` | {'int': 3916} |
| `kind` | {'str': 3916} |
| `memAvailableKb` | {'int': 3916} |
| `memTotalKb` | {'int': 3916} |
| `otherPssKb` | {'int': 3916} |
| `processes` | {'int': 3916} |
| `pssFallbackProcesses` | {'int': 3916} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3916} |
| `boundedLogPssKb` | {'int': 3916} |
| `boxNodeOtherPssKb` | {'int': 3916} |
| `cookiePersistPssKb` | {'int': 3916} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3916} |
| `execDaemonWindowProcesses` | {'int': 3916} |
| `execDaemonWindowPssKb` | {'int': 3916} |
| `kind` | {'str': 3916} |
| `playwrightServerPssKb` | {'int': 3916} |
| `playwrightWorkerPssKb` | {'int': 3916} |
| `sandHostPssKb` | {'int': 3916} |
| `sessionSyncPssKb` | {'int': 3916} |
| `supervisorPssKb` | {'int': 3916} |
| `uaGovernorPssKb` | {'int': 3916} |
| `unrecognizedNodeProcesses` | {'int': 3916} |
| `unrecognizedNodePssKb` | {'int': 3916} |
| `webBotAuthPssKb` | {'int': 3916} |
| `windowRouterPssKb` | {'int': 3916} |
| `xfcePanelPssKb` | {'int': 3916} |
| `xvfbPssKb` | {'int': 3916} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 904} |
| `kind` | {'str': 904} |
| `source` | {'str': 904} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3916 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
