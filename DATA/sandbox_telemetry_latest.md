# sandbox_telemetry_parse — 2026-12-16 07:47:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3419099 lines=7481
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3333 |
| `process_role_sample` | 3333 |
| `store_fuse_start` | 805 |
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
| `chromeBrowserPssKb` | {'int': 3333} |
| `chromeGpuPssKb` | {'int': 3333} |
| `chromeOtherPssKb` | {'int': 3333} |
| `chromeProcesses` | {'int': 3333} |
| `chromeProfiles` | {'int': 3333} |
| `chromeRendererMaxPssKb` | {'int': 3333} |
| `chromeRendererPssKb` | {'int': 3333} |
| `chromeRenderers` | {'int': 3333} |
| `chromeTabs` | {'int': 3333} |
| `chromeTabsProbedProfiles` | {'int': 3333} |
| `chromeUtilityPssKb` | {'int': 3333} |
| `desktopPssKb` | {'int': 3333} |
| `hostPssKb` | {'int': 3333} |
| `kind` | {'str': 3333} |
| `memAvailableKb` | {'int': 3333} |
| `memTotalKb` | {'int': 3333} |
| `otherPssKb` | {'int': 3333} |
| `processes` | {'int': 3333} |
| `pssFallbackProcesses` | {'int': 3333} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3333} |
| `boundedLogPssKb` | {'int': 3333} |
| `boxNodeOtherPssKb` | {'int': 3333} |
| `cookiePersistPssKb` | {'int': 3333} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3333} |
| `execDaemonWindowProcesses` | {'int': 3333} |
| `execDaemonWindowPssKb` | {'int': 3333} |
| `kind` | {'str': 3333} |
| `playwrightServerPssKb` | {'int': 3333} |
| `playwrightWorkerPssKb` | {'int': 3333} |
| `sandHostPssKb` | {'int': 3333} |
| `sessionSyncPssKb` | {'int': 3333} |
| `supervisorPssKb` | {'int': 3333} |
| `uaGovernorPssKb` | {'int': 3333} |
| `unrecognizedNodeProcesses` | {'int': 3333} |
| `unrecognizedNodePssKb` | {'int': 3333} |
| `webBotAuthPssKb` | {'int': 3333} |
| `windowRouterPssKb` | {'int': 3333} |
| `xfcePanelPssKb` | {'int': 3333} |
| `xvfbPssKb` | {'int': 3333} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 805} |
| `kind` | {'str': 805} |
| `source` | {'str': 805} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3333 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
