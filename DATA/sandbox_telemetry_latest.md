# sandbox_telemetry_parse — 2026-12-18 08:57:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5646064 lines=12247
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5506 |
| `process_role_sample` | 5506 |
| `store_fuse_start` | 1225 |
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
| `chromeBrowserPssKb` | {'int': 5506} |
| `chromeGpuPssKb` | {'int': 5506} |
| `chromeOtherPssKb` | {'int': 5506} |
| `chromeProcesses` | {'int': 5506} |
| `chromeProfiles` | {'int': 5506} |
| `chromeRendererMaxPssKb` | {'int': 5506} |
| `chromeRendererPssKb` | {'int': 5506} |
| `chromeRenderers` | {'int': 5506} |
| `chromeTabs` | {'int': 5506} |
| `chromeTabsProbedProfiles` | {'int': 5506} |
| `chromeUtilityPssKb` | {'int': 5506} |
| `desktopPssKb` | {'int': 5506} |
| `hostPssKb` | {'int': 5506} |
| `kind` | {'str': 5506} |
| `memAvailableKb` | {'int': 5506} |
| `memTotalKb` | {'int': 5506} |
| `otherPssKb` | {'int': 5506} |
| `processes` | {'int': 5506} |
| `pssFallbackProcesses` | {'int': 5506} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5506} |
| `boundedLogPssKb` | {'int': 5506} |
| `boxNodeOtherPssKb` | {'int': 5506} |
| `cookiePersistPssKb` | {'int': 5506} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5506} |
| `execDaemonWindowProcesses` | {'int': 5506} |
| `execDaemonWindowPssKb` | {'int': 5506} |
| `kind` | {'str': 5506} |
| `playwrightServerPssKb` | {'int': 5506} |
| `playwrightWorkerPssKb` | {'int': 5506} |
| `sandHostPssKb` | {'int': 5506} |
| `sessionSyncPssKb` | {'int': 5506} |
| `supervisorPssKb` | {'int': 5506} |
| `uaGovernorPssKb` | {'int': 5506} |
| `unrecognizedNodeProcesses` | {'int': 5506} |
| `unrecognizedNodePssKb` | {'int': 5506} |
| `webBotAuthPssKb` | {'int': 5506} |
| `windowRouterPssKb` | {'int': 5506} |
| `xfcePanelPssKb` | {'int': 5506} |
| `xvfbPssKb` | {'int': 5506} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1225} |
| `kind` | {'str': 1225} |
| `source` | {'str': 1225} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5506 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
