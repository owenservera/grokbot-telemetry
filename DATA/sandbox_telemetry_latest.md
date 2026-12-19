# sandbox_telemetry_parse — 2026-12-19 03:12:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6414119 lines=13916
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6257 |
| `process_role_sample` | 6257 |
| `store_fuse_start` | 1392 |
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
| `chromeBrowserPssKb` | {'int': 6257} |
| `chromeGpuPssKb` | {'int': 6257} |
| `chromeOtherPssKb` | {'int': 6257} |
| `chromeProcesses` | {'int': 6257} |
| `chromeProfiles` | {'int': 6257} |
| `chromeRendererMaxPssKb` | {'int': 6257} |
| `chromeRendererPssKb` | {'int': 6257} |
| `chromeRenderers` | {'int': 6257} |
| `chromeTabs` | {'int': 6257} |
| `chromeTabsProbedProfiles` | {'int': 6257} |
| `chromeUtilityPssKb` | {'int': 6257} |
| `desktopPssKb` | {'int': 6257} |
| `hostPssKb` | {'int': 6257} |
| `kind` | {'str': 6257} |
| `memAvailableKb` | {'int': 6257} |
| `memTotalKb` | {'int': 6257} |
| `otherPssKb` | {'int': 6257} |
| `processes` | {'int': 6257} |
| `pssFallbackProcesses` | {'int': 6257} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6257} |
| `boundedLogPssKb` | {'int': 6257} |
| `boxNodeOtherPssKb` | {'int': 6257} |
| `cookiePersistPssKb` | {'int': 6257} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6257} |
| `execDaemonWindowProcesses` | {'int': 6257} |
| `execDaemonWindowPssKb` | {'int': 6257} |
| `kind` | {'str': 6257} |
| `playwrightServerPssKb` | {'int': 6257} |
| `playwrightWorkerPssKb` | {'int': 6257} |
| `sandHostPssKb` | {'int': 6257} |
| `sessionSyncPssKb` | {'int': 6257} |
| `supervisorPssKb` | {'int': 6257} |
| `uaGovernorPssKb` | {'int': 6257} |
| `unrecognizedNodeProcesses` | {'int': 6257} |
| `unrecognizedNodePssKb` | {'int': 6257} |
| `webBotAuthPssKb` | {'int': 6257} |
| `windowRouterPssKb` | {'int': 6257} |
| `xfcePanelPssKb` | {'int': 6257} |
| `xvfbPssKb` | {'int': 6257} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1392} |
| `kind` | {'str': 1392} |
| `source` | {'str': 1392} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6257 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
