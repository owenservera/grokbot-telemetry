# sandbox_telemetry_parse — 2026-12-19 00:12:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6276546 lines=13622
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6122 |
| `process_role_sample` | 6122 |
| `store_fuse_start` | 1368 |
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
| `chromeBrowserPssKb` | {'int': 6122} |
| `chromeGpuPssKb` | {'int': 6122} |
| `chromeOtherPssKb` | {'int': 6122} |
| `chromeProcesses` | {'int': 6122} |
| `chromeProfiles` | {'int': 6122} |
| `chromeRendererMaxPssKb` | {'int': 6122} |
| `chromeRendererPssKb` | {'int': 6122} |
| `chromeRenderers` | {'int': 6122} |
| `chromeTabs` | {'int': 6122} |
| `chromeTabsProbedProfiles` | {'int': 6122} |
| `chromeUtilityPssKb` | {'int': 6122} |
| `desktopPssKb` | {'int': 6122} |
| `hostPssKb` | {'int': 6122} |
| `kind` | {'str': 6122} |
| `memAvailableKb` | {'int': 6122} |
| `memTotalKb` | {'int': 6122} |
| `otherPssKb` | {'int': 6122} |
| `processes` | {'int': 6122} |
| `pssFallbackProcesses` | {'int': 6122} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6122} |
| `boundedLogPssKb` | {'int': 6122} |
| `boxNodeOtherPssKb` | {'int': 6122} |
| `cookiePersistPssKb` | {'int': 6122} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6122} |
| `execDaemonWindowProcesses` | {'int': 6122} |
| `execDaemonWindowPssKb` | {'int': 6122} |
| `kind` | {'str': 6122} |
| `playwrightServerPssKb` | {'int': 6122} |
| `playwrightWorkerPssKb` | {'int': 6122} |
| `sandHostPssKb` | {'int': 6122} |
| `sessionSyncPssKb` | {'int': 6122} |
| `supervisorPssKb` | {'int': 6122} |
| `uaGovernorPssKb` | {'int': 6122} |
| `unrecognizedNodeProcesses` | {'int': 6122} |
| `unrecognizedNodePssKb` | {'int': 6122} |
| `webBotAuthPssKb` | {'int': 6122} |
| `windowRouterPssKb` | {'int': 6122} |
| `xfcePanelPssKb` | {'int': 6122} |
| `xvfbPssKb` | {'int': 6122} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1368} |
| `kind` | {'str': 1368} |
| `source` | {'str': 1368} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6122 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
