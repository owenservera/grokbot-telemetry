# sandbox_telemetry_parse — 2026-12-16 05:00:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3302725 lines=7227
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3220 |
| `process_role_sample` | 3220 |
| `store_fuse_start` | 777 |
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
| `chromeBrowserPssKb` | {'int': 3220} |
| `chromeGpuPssKb` | {'int': 3220} |
| `chromeOtherPssKb` | {'int': 3220} |
| `chromeProcesses` | {'int': 3220} |
| `chromeProfiles` | {'int': 3220} |
| `chromeRendererMaxPssKb` | {'int': 3220} |
| `chromeRendererPssKb` | {'int': 3220} |
| `chromeRenderers` | {'int': 3220} |
| `chromeTabs` | {'int': 3220} |
| `chromeTabsProbedProfiles` | {'int': 3220} |
| `chromeUtilityPssKb` | {'int': 3220} |
| `desktopPssKb` | {'int': 3220} |
| `hostPssKb` | {'int': 3220} |
| `kind` | {'str': 3220} |
| `memAvailableKb` | {'int': 3220} |
| `memTotalKb` | {'int': 3220} |
| `otherPssKb` | {'int': 3220} |
| `processes` | {'int': 3220} |
| `pssFallbackProcesses` | {'int': 3220} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3220} |
| `boundedLogPssKb` | {'int': 3220} |
| `boxNodeOtherPssKb` | {'int': 3220} |
| `cookiePersistPssKb` | {'int': 3220} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3220} |
| `execDaemonWindowProcesses` | {'int': 3220} |
| `execDaemonWindowPssKb` | {'int': 3220} |
| `kind` | {'str': 3220} |
| `playwrightServerPssKb` | {'int': 3220} |
| `playwrightWorkerPssKb` | {'int': 3220} |
| `sandHostPssKb` | {'int': 3220} |
| `sessionSyncPssKb` | {'int': 3220} |
| `supervisorPssKb` | {'int': 3220} |
| `uaGovernorPssKb` | {'int': 3220} |
| `unrecognizedNodeProcesses` | {'int': 3220} |
| `unrecognizedNodePssKb` | {'int': 3220} |
| `webBotAuthPssKb` | {'int': 3220} |
| `windowRouterPssKb` | {'int': 3220} |
| `xfcePanelPssKb` | {'int': 3220} |
| `xvfbPssKb` | {'int': 3220} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 777} |
| `kind` | {'str': 777} |
| `source` | {'str': 777} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3220 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
