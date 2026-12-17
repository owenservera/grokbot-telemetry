# sandbox_telemetry_parse — 2026-12-17 10:50:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4656421 lines=10118
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4540 |
| `process_role_sample` | 4540 |
| `store_fuse_start` | 1028 |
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
| `chromeBrowserPssKb` | {'int': 4540} |
| `chromeGpuPssKb` | {'int': 4540} |
| `chromeOtherPssKb` | {'int': 4540} |
| `chromeProcesses` | {'int': 4540} |
| `chromeProfiles` | {'int': 4540} |
| `chromeRendererMaxPssKb` | {'int': 4540} |
| `chromeRendererPssKb` | {'int': 4540} |
| `chromeRenderers` | {'int': 4540} |
| `chromeTabs` | {'int': 4540} |
| `chromeTabsProbedProfiles` | {'int': 4540} |
| `chromeUtilityPssKb` | {'int': 4540} |
| `desktopPssKb` | {'int': 4540} |
| `hostPssKb` | {'int': 4540} |
| `kind` | {'str': 4540} |
| `memAvailableKb` | {'int': 4540} |
| `memTotalKb` | {'int': 4540} |
| `otherPssKb` | {'int': 4540} |
| `processes` | {'int': 4540} |
| `pssFallbackProcesses` | {'int': 4540} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4540} |
| `boundedLogPssKb` | {'int': 4540} |
| `boxNodeOtherPssKb` | {'int': 4540} |
| `cookiePersistPssKb` | {'int': 4540} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4540} |
| `execDaemonWindowProcesses` | {'int': 4540} |
| `execDaemonWindowPssKb` | {'int': 4540} |
| `kind` | {'str': 4540} |
| `playwrightServerPssKb` | {'int': 4540} |
| `playwrightWorkerPssKb` | {'int': 4540} |
| `sandHostPssKb` | {'int': 4540} |
| `sessionSyncPssKb` | {'int': 4540} |
| `supervisorPssKb` | {'int': 4540} |
| `uaGovernorPssKb` | {'int': 4540} |
| `unrecognizedNodeProcesses` | {'int': 4540} |
| `unrecognizedNodePssKb` | {'int': 4540} |
| `webBotAuthPssKb` | {'int': 4540} |
| `windowRouterPssKb` | {'int': 4540} |
| `xfcePanelPssKb` | {'int': 4540} |
| `xvfbPssKb` | {'int': 4540} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1028} |
| `kind` | {'str': 1028} |
| `source` | {'str': 1028} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4540 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
