# sandbox_telemetry_parse — 2026-12-16 13:47:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3676553 lines=8031
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3584 |
| `process_role_sample` | 3584 |
| `store_fuse_start` | 853 |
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
| `chromeBrowserPssKb` | {'int': 3584} |
| `chromeGpuPssKb` | {'int': 3584} |
| `chromeOtherPssKb` | {'int': 3584} |
| `chromeProcesses` | {'int': 3584} |
| `chromeProfiles` | {'int': 3584} |
| `chromeRendererMaxPssKb` | {'int': 3584} |
| `chromeRendererPssKb` | {'int': 3584} |
| `chromeRenderers` | {'int': 3584} |
| `chromeTabs` | {'int': 3584} |
| `chromeTabsProbedProfiles` | {'int': 3584} |
| `chromeUtilityPssKb` | {'int': 3584} |
| `desktopPssKb` | {'int': 3584} |
| `hostPssKb` | {'int': 3584} |
| `kind` | {'str': 3584} |
| `memAvailableKb` | {'int': 3584} |
| `memTotalKb` | {'int': 3584} |
| `otherPssKb` | {'int': 3584} |
| `processes` | {'int': 3584} |
| `pssFallbackProcesses` | {'int': 3584} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3584} |
| `boundedLogPssKb` | {'int': 3584} |
| `boxNodeOtherPssKb` | {'int': 3584} |
| `cookiePersistPssKb` | {'int': 3584} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3584} |
| `execDaemonWindowProcesses` | {'int': 3584} |
| `execDaemonWindowPssKb` | {'int': 3584} |
| `kind` | {'str': 3584} |
| `playwrightServerPssKb` | {'int': 3584} |
| `playwrightWorkerPssKb` | {'int': 3584} |
| `sandHostPssKb` | {'int': 3584} |
| `sessionSyncPssKb` | {'int': 3584} |
| `supervisorPssKb` | {'int': 3584} |
| `uaGovernorPssKb` | {'int': 3584} |
| `unrecognizedNodeProcesses` | {'int': 3584} |
| `unrecognizedNodePssKb` | {'int': 3584} |
| `webBotAuthPssKb` | {'int': 3584} |
| `windowRouterPssKb` | {'int': 3584} |
| `xfcePanelPssKb` | {'int': 3584} |
| `xvfbPssKb` | {'int': 3584} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 853} |
| `kind` | {'str': 853} |
| `source` | {'str': 853} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3584 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
