# sandbox_telemetry_parse — 2026-12-21 23:05:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7005652 lines=15189
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6836 |
| `process_role_sample` | 6836 |
| `store_fuse_start` | 1505 |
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
| `chromeBrowserPssKb` | {'int': 6836} |
| `chromeGpuPssKb` | {'int': 6836} |
| `chromeOtherPssKb` | {'int': 6836} |
| `chromeProcesses` | {'int': 6836} |
| `chromeProfiles` | {'int': 6836} |
| `chromeRendererMaxPssKb` | {'int': 6836} |
| `chromeRendererPssKb` | {'int': 6836} |
| `chromeRenderers` | {'int': 6836} |
| `chromeTabs` | {'int': 6836} |
| `chromeTabsProbedProfiles` | {'int': 6836} |
| `chromeUtilityPssKb` | {'int': 6836} |
| `desktopPssKb` | {'int': 6836} |
| `hostPssKb` | {'int': 6836} |
| `kind` | {'str': 6836} |
| `memAvailableKb` | {'int': 6836} |
| `memTotalKb` | {'int': 6836} |
| `otherPssKb` | {'int': 6836} |
| `processes` | {'int': 6836} |
| `pssFallbackProcesses` | {'int': 6836} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6836} |
| `boundedLogPssKb` | {'int': 6836} |
| `boxNodeOtherPssKb` | {'int': 6836} |
| `cookiePersistPssKb` | {'int': 6836} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6836} |
| `execDaemonWindowProcesses` | {'int': 6836} |
| `execDaemonWindowPssKb` | {'int': 6836} |
| `kind` | {'str': 6836} |
| `playwrightServerPssKb` | {'int': 6836} |
| `playwrightWorkerPssKb` | {'int': 6836} |
| `sandHostPssKb` | {'int': 6836} |
| `sessionSyncPssKb` | {'int': 6836} |
| `supervisorPssKb` | {'int': 6836} |
| `uaGovernorPssKb` | {'int': 6836} |
| `unrecognizedNodeProcesses` | {'int': 6836} |
| `unrecognizedNodePssKb` | {'int': 6836} |
| `webBotAuthPssKb` | {'int': 6836} |
| `windowRouterPssKb` | {'int': 6836} |
| `xfcePanelPssKb` | {'int': 6836} |
| `xvfbPssKb` | {'int': 6836} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1505} |
| `kind` | {'str': 1505} |
| `source` | {'str': 1505} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6836 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
