# sandbox_telemetry_parse — 2026-12-16 20:19:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3983461 lines=8678
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3884 |
| `process_role_sample` | 3884 |
| `store_fuse_start` | 900 |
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
| `chromeBrowserPssKb` | {'int': 3884} |
| `chromeGpuPssKb` | {'int': 3884} |
| `chromeOtherPssKb` | {'int': 3884} |
| `chromeProcesses` | {'int': 3884} |
| `chromeProfiles` | {'int': 3884} |
| `chromeRendererMaxPssKb` | {'int': 3884} |
| `chromeRendererPssKb` | {'int': 3884} |
| `chromeRenderers` | {'int': 3884} |
| `chromeTabs` | {'int': 3884} |
| `chromeTabsProbedProfiles` | {'int': 3884} |
| `chromeUtilityPssKb` | {'int': 3884} |
| `desktopPssKb` | {'int': 3884} |
| `hostPssKb` | {'int': 3884} |
| `kind` | {'str': 3884} |
| `memAvailableKb` | {'int': 3884} |
| `memTotalKb` | {'int': 3884} |
| `otherPssKb` | {'int': 3884} |
| `processes` | {'int': 3884} |
| `pssFallbackProcesses` | {'int': 3884} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3884} |
| `boundedLogPssKb` | {'int': 3884} |
| `boxNodeOtherPssKb` | {'int': 3884} |
| `cookiePersistPssKb` | {'int': 3884} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3884} |
| `execDaemonWindowProcesses` | {'int': 3884} |
| `execDaemonWindowPssKb` | {'int': 3884} |
| `kind` | {'str': 3884} |
| `playwrightServerPssKb` | {'int': 3884} |
| `playwrightWorkerPssKb` | {'int': 3884} |
| `sandHostPssKb` | {'int': 3884} |
| `sessionSyncPssKb` | {'int': 3884} |
| `supervisorPssKb` | {'int': 3884} |
| `uaGovernorPssKb` | {'int': 3884} |
| `unrecognizedNodeProcesses` | {'int': 3884} |
| `unrecognizedNodePssKb` | {'int': 3884} |
| `webBotAuthPssKb` | {'int': 3884} |
| `windowRouterPssKb` | {'int': 3884} |
| `xfcePanelPssKb` | {'int': 3884} |
| `xvfbPssKb` | {'int': 3884} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 900} |
| `kind` | {'str': 900} |
| `source` | {'str': 900} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3884 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
