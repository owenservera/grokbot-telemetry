# sandbox_telemetry_parse — 2026-12-18 16:29:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5955011 lines=12919
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5808 |
| `process_role_sample` | 5808 |
| `store_fuse_start` | 1293 |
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
| `chromeBrowserPssKb` | {'int': 5808} |
| `chromeGpuPssKb` | {'int': 5808} |
| `chromeOtherPssKb` | {'int': 5808} |
| `chromeProcesses` | {'int': 5808} |
| `chromeProfiles` | {'int': 5808} |
| `chromeRendererMaxPssKb` | {'int': 5808} |
| `chromeRendererPssKb` | {'int': 5808} |
| `chromeRenderers` | {'int': 5808} |
| `chromeTabs` | {'int': 5808} |
| `chromeTabsProbedProfiles` | {'int': 5808} |
| `chromeUtilityPssKb` | {'int': 5808} |
| `desktopPssKb` | {'int': 5808} |
| `hostPssKb` | {'int': 5808} |
| `kind` | {'str': 5808} |
| `memAvailableKb` | {'int': 5808} |
| `memTotalKb` | {'int': 5808} |
| `otherPssKb` | {'int': 5808} |
| `processes` | {'int': 5808} |
| `pssFallbackProcesses` | {'int': 5808} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5808} |
| `boundedLogPssKb` | {'int': 5808} |
| `boxNodeOtherPssKb` | {'int': 5808} |
| `cookiePersistPssKb` | {'int': 5808} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5808} |
| `execDaemonWindowProcesses` | {'int': 5808} |
| `execDaemonWindowPssKb` | {'int': 5808} |
| `kind` | {'str': 5808} |
| `playwrightServerPssKb` | {'int': 5808} |
| `playwrightWorkerPssKb` | {'int': 5808} |
| `sandHostPssKb` | {'int': 5808} |
| `sessionSyncPssKb` | {'int': 5808} |
| `supervisorPssKb` | {'int': 5808} |
| `uaGovernorPssKb` | {'int': 5808} |
| `unrecognizedNodeProcesses` | {'int': 5808} |
| `unrecognizedNodePssKb` | {'int': 5808} |
| `webBotAuthPssKb` | {'int': 5808} |
| `windowRouterPssKb` | {'int': 5808} |
| `xfcePanelPssKb` | {'int': 5808} |
| `xvfbPssKb` | {'int': 5808} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1293} |
| `kind` | {'str': 1293} |
| `source` | {'str': 1293} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5808 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
