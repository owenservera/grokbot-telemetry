# sandbox_telemetry_parse — 2026-12-18 10:13:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5700116 lines=12363
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5559 |
| `process_role_sample` | 5559 |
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
| `chromeBrowserPssKb` | {'int': 5559} |
| `chromeGpuPssKb` | {'int': 5559} |
| `chromeOtherPssKb` | {'int': 5559} |
| `chromeProcesses` | {'int': 5559} |
| `chromeProfiles` | {'int': 5559} |
| `chromeRendererMaxPssKb` | {'int': 5559} |
| `chromeRendererPssKb` | {'int': 5559} |
| `chromeRenderers` | {'int': 5559} |
| `chromeTabs` | {'int': 5559} |
| `chromeTabsProbedProfiles` | {'int': 5559} |
| `chromeUtilityPssKb` | {'int': 5559} |
| `desktopPssKb` | {'int': 5559} |
| `hostPssKb` | {'int': 5559} |
| `kind` | {'str': 5559} |
| `memAvailableKb` | {'int': 5559} |
| `memTotalKb` | {'int': 5559} |
| `otherPssKb` | {'int': 5559} |
| `processes` | {'int': 5559} |
| `pssFallbackProcesses` | {'int': 5559} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5559} |
| `boundedLogPssKb` | {'int': 5559} |
| `boxNodeOtherPssKb` | {'int': 5559} |
| `cookiePersistPssKb` | {'int': 5559} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5559} |
| `execDaemonWindowProcesses` | {'int': 5559} |
| `execDaemonWindowPssKb` | {'int': 5559} |
| `kind` | {'str': 5559} |
| `playwrightServerPssKb` | {'int': 5559} |
| `playwrightWorkerPssKb` | {'int': 5559} |
| `sandHostPssKb` | {'int': 5559} |
| `sessionSyncPssKb` | {'int': 5559} |
| `supervisorPssKb` | {'int': 5559} |
| `uaGovernorPssKb` | {'int': 5559} |
| `unrecognizedNodeProcesses` | {'int': 5559} |
| `unrecognizedNodePssKb` | {'int': 5559} |
| `webBotAuthPssKb` | {'int': 5559} |
| `windowRouterPssKb` | {'int': 5559} |
| `xfcePanelPssKb` | {'int': 5559} |
| `xvfbPssKb` | {'int': 5559} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1235} |
| `kind` | {'str': 1235} |
| `source` | {'str': 1235} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5559 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
