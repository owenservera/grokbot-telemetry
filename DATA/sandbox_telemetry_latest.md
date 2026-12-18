# sandbox_telemetry_parse — 2026-12-18 01:24:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5310277 lines=11524
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5177 |
| `process_role_sample` | 5177 |
| `store_fuse_start` | 1160 |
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
| `chromeBrowserPssKb` | {'int': 5177} |
| `chromeGpuPssKb` | {'int': 5177} |
| `chromeOtherPssKb` | {'int': 5177} |
| `chromeProcesses` | {'int': 5177} |
| `chromeProfiles` | {'int': 5177} |
| `chromeRendererMaxPssKb` | {'int': 5177} |
| `chromeRendererPssKb` | {'int': 5177} |
| `chromeRenderers` | {'int': 5177} |
| `chromeTabs` | {'int': 5177} |
| `chromeTabsProbedProfiles` | {'int': 5177} |
| `chromeUtilityPssKb` | {'int': 5177} |
| `desktopPssKb` | {'int': 5177} |
| `hostPssKb` | {'int': 5177} |
| `kind` | {'str': 5177} |
| `memAvailableKb` | {'int': 5177} |
| `memTotalKb` | {'int': 5177} |
| `otherPssKb` | {'int': 5177} |
| `processes` | {'int': 5177} |
| `pssFallbackProcesses` | {'int': 5177} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5177} |
| `boundedLogPssKb` | {'int': 5177} |
| `boxNodeOtherPssKb` | {'int': 5177} |
| `cookiePersistPssKb` | {'int': 5177} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5177} |
| `execDaemonWindowProcesses` | {'int': 5177} |
| `execDaemonWindowPssKb` | {'int': 5177} |
| `kind` | {'str': 5177} |
| `playwrightServerPssKb` | {'int': 5177} |
| `playwrightWorkerPssKb` | {'int': 5177} |
| `sandHostPssKb` | {'int': 5177} |
| `sessionSyncPssKb` | {'int': 5177} |
| `supervisorPssKb` | {'int': 5177} |
| `uaGovernorPssKb` | {'int': 5177} |
| `unrecognizedNodeProcesses` | {'int': 5177} |
| `unrecognizedNodePssKb` | {'int': 5177} |
| `webBotAuthPssKb` | {'int': 5177} |
| `windowRouterPssKb` | {'int': 5177} |
| `xfcePanelPssKb` | {'int': 5177} |
| `xvfbPssKb` | {'int': 5177} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1160} |
| `kind` | {'str': 1160} |
| `source` | {'str': 1160} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5177 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
