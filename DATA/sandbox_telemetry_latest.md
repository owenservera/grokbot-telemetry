# sandbox_telemetry_parse — 2026-12-18 23:27:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6246785 lines=13556
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6093 |
| `process_role_sample` | 6093 |
| `store_fuse_start` | 1360 |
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
| `chromeBrowserPssKb` | {'int': 6093} |
| `chromeGpuPssKb` | {'int': 6093} |
| `chromeOtherPssKb` | {'int': 6093} |
| `chromeProcesses` | {'int': 6093} |
| `chromeProfiles` | {'int': 6093} |
| `chromeRendererMaxPssKb` | {'int': 6093} |
| `chromeRendererPssKb` | {'int': 6093} |
| `chromeRenderers` | {'int': 6093} |
| `chromeTabs` | {'int': 6093} |
| `chromeTabsProbedProfiles` | {'int': 6093} |
| `chromeUtilityPssKb` | {'int': 6093} |
| `desktopPssKb` | {'int': 6093} |
| `hostPssKb` | {'int': 6093} |
| `kind` | {'str': 6093} |
| `memAvailableKb` | {'int': 6093} |
| `memTotalKb` | {'int': 6093} |
| `otherPssKb` | {'int': 6093} |
| `processes` | {'int': 6093} |
| `pssFallbackProcesses` | {'int': 6093} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6093} |
| `boundedLogPssKb` | {'int': 6093} |
| `boxNodeOtherPssKb` | {'int': 6093} |
| `cookiePersistPssKb` | {'int': 6093} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6093} |
| `execDaemonWindowProcesses` | {'int': 6093} |
| `execDaemonWindowPssKb` | {'int': 6093} |
| `kind` | {'str': 6093} |
| `playwrightServerPssKb` | {'int': 6093} |
| `playwrightWorkerPssKb` | {'int': 6093} |
| `sandHostPssKb` | {'int': 6093} |
| `sessionSyncPssKb` | {'int': 6093} |
| `supervisorPssKb` | {'int': 6093} |
| `uaGovernorPssKb` | {'int': 6093} |
| `unrecognizedNodeProcesses` | {'int': 6093} |
| `unrecognizedNodePssKb` | {'int': 6093} |
| `webBotAuthPssKb` | {'int': 6093} |
| `windowRouterPssKb` | {'int': 6093} |
| `xfcePanelPssKb` | {'int': 6093} |
| `xvfbPssKb` | {'int': 6093} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1360} |
| `kind` | {'str': 1360} |
| `source` | {'str': 1360} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6093 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
