# sandbox_telemetry_parse — 2026-12-17 00:44:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4194561 lines=9127
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4090 |
| `process_role_sample` | 4090 |
| `store_fuse_start` | 937 |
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
| `chromeBrowserPssKb` | {'int': 4090} |
| `chromeGpuPssKb` | {'int': 4090} |
| `chromeOtherPssKb` | {'int': 4090} |
| `chromeProcesses` | {'int': 4090} |
| `chromeProfiles` | {'int': 4090} |
| `chromeRendererMaxPssKb` | {'int': 4090} |
| `chromeRendererPssKb` | {'int': 4090} |
| `chromeRenderers` | {'int': 4090} |
| `chromeTabs` | {'int': 4090} |
| `chromeTabsProbedProfiles` | {'int': 4090} |
| `chromeUtilityPssKb` | {'int': 4090} |
| `desktopPssKb` | {'int': 4090} |
| `hostPssKb` | {'int': 4090} |
| `kind` | {'str': 4090} |
| `memAvailableKb` | {'int': 4090} |
| `memTotalKb` | {'int': 4090} |
| `otherPssKb` | {'int': 4090} |
| `processes` | {'int': 4090} |
| `pssFallbackProcesses` | {'int': 4090} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4090} |
| `boundedLogPssKb` | {'int': 4090} |
| `boxNodeOtherPssKb` | {'int': 4090} |
| `cookiePersistPssKb` | {'int': 4090} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4090} |
| `execDaemonWindowProcesses` | {'int': 4090} |
| `execDaemonWindowPssKb` | {'int': 4090} |
| `kind` | {'str': 4090} |
| `playwrightServerPssKb` | {'int': 4090} |
| `playwrightWorkerPssKb` | {'int': 4090} |
| `sandHostPssKb` | {'int': 4090} |
| `sessionSyncPssKb` | {'int': 4090} |
| `supervisorPssKb` | {'int': 4090} |
| `uaGovernorPssKb` | {'int': 4090} |
| `unrecognizedNodeProcesses` | {'int': 4090} |
| `unrecognizedNodePssKb` | {'int': 4090} |
| `webBotAuthPssKb` | {'int': 4090} |
| `windowRouterPssKb` | {'int': 4090} |
| `xfcePanelPssKb` | {'int': 4090} |
| `xvfbPssKb` | {'int': 4090} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 937} |
| `kind` | {'str': 937} |
| `source` | {'str': 937} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4090 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
