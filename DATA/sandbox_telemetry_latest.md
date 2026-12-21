# sandbox_telemetry_parse — 2026-12-21 14:55:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6645640 lines=14419
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6483 |
| `process_role_sample` | 6483 |
| `store_fuse_start` | 1441 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6483} |
| `chromeGpuPssKb` | {'int': 6483} |
| `chromeOtherPssKb` | {'int': 6483} |
| `chromeProcesses` | {'int': 6483} |
| `chromeProfiles` | {'int': 6483} |
| `chromeRendererMaxPssKb` | {'int': 6483} |
| `chromeRendererPssKb` | {'int': 6483} |
| `chromeRenderers` | {'int': 6483} |
| `chromeTabs` | {'int': 6483} |
| `chromeTabsProbedProfiles` | {'int': 6483} |
| `chromeUtilityPssKb` | {'int': 6483} |
| `desktopPssKb` | {'int': 6483} |
| `hostPssKb` | {'int': 6483} |
| `kind` | {'str': 6483} |
| `memAvailableKb` | {'int': 6483} |
| `memTotalKb` | {'int': 6483} |
| `otherPssKb` | {'int': 6483} |
| `processes` | {'int': 6483} |
| `pssFallbackProcesses` | {'int': 6483} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6483} |
| `boundedLogPssKb` | {'int': 6483} |
| `boxNodeOtherPssKb` | {'int': 6483} |
| `cookiePersistPssKb` | {'int': 6483} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6483} |
| `execDaemonWindowProcesses` | {'int': 6483} |
| `execDaemonWindowPssKb` | {'int': 6483} |
| `kind` | {'str': 6483} |
| `playwrightServerPssKb` | {'int': 6483} |
| `playwrightWorkerPssKb` | {'int': 6483} |
| `sandHostPssKb` | {'int': 6483} |
| `sessionSyncPssKb` | {'int': 6483} |
| `supervisorPssKb` | {'int': 6483} |
| `uaGovernorPssKb` | {'int': 6483} |
| `unrecognizedNodeProcesses` | {'int': 6483} |
| `unrecognizedNodePssKb` | {'int': 6483} |
| `webBotAuthPssKb` | {'int': 6483} |
| `windowRouterPssKb` | {'int': 6483} |
| `xfcePanelPssKb` | {'int': 6483} |
| `xvfbPssKb` | {'int': 6483} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1441} |
| `kind` | {'str': 1441} |
| `source` | {'str': 1441} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6483 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
