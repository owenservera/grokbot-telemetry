# sandbox_telemetry_parse — 2026-12-17 17:30:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4968309 lines=10786
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4844 |
| `process_role_sample` | 4844 |
| `store_fuse_start` | 1088 |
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
| `chromeBrowserPssKb` | {'int': 4844} |
| `chromeGpuPssKb` | {'int': 4844} |
| `chromeOtherPssKb` | {'int': 4844} |
| `chromeProcesses` | {'int': 4844} |
| `chromeProfiles` | {'int': 4844} |
| `chromeRendererMaxPssKb` | {'int': 4844} |
| `chromeRendererPssKb` | {'int': 4844} |
| `chromeRenderers` | {'int': 4844} |
| `chromeTabs` | {'int': 4844} |
| `chromeTabsProbedProfiles` | {'int': 4844} |
| `chromeUtilityPssKb` | {'int': 4844} |
| `desktopPssKb` | {'int': 4844} |
| `hostPssKb` | {'int': 4844} |
| `kind` | {'str': 4844} |
| `memAvailableKb` | {'int': 4844} |
| `memTotalKb` | {'int': 4844} |
| `otherPssKb` | {'int': 4844} |
| `processes` | {'int': 4844} |
| `pssFallbackProcesses` | {'int': 4844} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4844} |
| `boundedLogPssKb` | {'int': 4844} |
| `boxNodeOtherPssKb` | {'int': 4844} |
| `cookiePersistPssKb` | {'int': 4844} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4844} |
| `execDaemonWindowProcesses` | {'int': 4844} |
| `execDaemonWindowPssKb` | {'int': 4844} |
| `kind` | {'str': 4844} |
| `playwrightServerPssKb` | {'int': 4844} |
| `playwrightWorkerPssKb` | {'int': 4844} |
| `sandHostPssKb` | {'int': 4844} |
| `sessionSyncPssKb` | {'int': 4844} |
| `supervisorPssKb` | {'int': 4844} |
| `uaGovernorPssKb` | {'int': 4844} |
| `unrecognizedNodeProcesses` | {'int': 4844} |
| `unrecognizedNodePssKb` | {'int': 4844} |
| `webBotAuthPssKb` | {'int': 4844} |
| `windowRouterPssKb` | {'int': 4844} |
| `xfcePanelPssKb` | {'int': 4844} |
| `xvfbPssKb` | {'int': 4844} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1088} |
| `kind` | {'str': 1088} |
| `source` | {'str': 1088} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4844 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
