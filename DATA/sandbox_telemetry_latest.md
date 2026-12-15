# sandbox_telemetry_parse — 2026-12-15 21:13:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2971452 lines=6508
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2898 |
| `process_role_sample` | 2898 |
| `store_fuse_start` | 702 |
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
| `chromeBrowserPssKb` | {'int': 2898} |
| `chromeGpuPssKb` | {'int': 2898} |
| `chromeOtherPssKb` | {'int': 2898} |
| `chromeProcesses` | {'int': 2898} |
| `chromeProfiles` | {'int': 2898} |
| `chromeRendererMaxPssKb` | {'int': 2898} |
| `chromeRendererPssKb` | {'int': 2898} |
| `chromeRenderers` | {'int': 2898} |
| `chromeTabs` | {'int': 2898} |
| `chromeTabsProbedProfiles` | {'int': 2898} |
| `chromeUtilityPssKb` | {'int': 2898} |
| `desktopPssKb` | {'int': 2898} |
| `hostPssKb` | {'int': 2898} |
| `kind` | {'str': 2898} |
| `memAvailableKb` | {'int': 2898} |
| `memTotalKb` | {'int': 2898} |
| `otherPssKb` | {'int': 2898} |
| `processes` | {'int': 2898} |
| `pssFallbackProcesses` | {'int': 2898} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2898} |
| `boundedLogPssKb` | {'int': 2898} |
| `boxNodeOtherPssKb` | {'int': 2898} |
| `cookiePersistPssKb` | {'int': 2898} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2898} |
| `execDaemonWindowProcesses` | {'int': 2898} |
| `execDaemonWindowPssKb` | {'int': 2898} |
| `kind` | {'str': 2898} |
| `playwrightServerPssKb` | {'int': 2898} |
| `playwrightWorkerPssKb` | {'int': 2898} |
| `sandHostPssKb` | {'int': 2898} |
| `sessionSyncPssKb` | {'int': 2898} |
| `supervisorPssKb` | {'int': 2898} |
| `uaGovernorPssKb` | {'int': 2898} |
| `unrecognizedNodeProcesses` | {'int': 2898} |
| `unrecognizedNodePssKb` | {'int': 2898} |
| `webBotAuthPssKb` | {'int': 2898} |
| `windowRouterPssKb` | {'int': 2898} |
| `xfcePanelPssKb` | {'int': 2898} |
| `xvfbPssKb` | {'int': 2898} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 702} |
| `kind` | {'str': 702} |
| `source` | {'str': 702} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2898 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
