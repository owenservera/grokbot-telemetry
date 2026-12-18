# sandbox_telemetry_parse — 2026-12-18 22:42:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6216017 lines=13488
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6063 |
| `process_role_sample` | 6063 |
| `store_fuse_start` | 1352 |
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
| `chromeBrowserPssKb` | {'int': 6063} |
| `chromeGpuPssKb` | {'int': 6063} |
| `chromeOtherPssKb` | {'int': 6063} |
| `chromeProcesses` | {'int': 6063} |
| `chromeProfiles` | {'int': 6063} |
| `chromeRendererMaxPssKb` | {'int': 6063} |
| `chromeRendererPssKb` | {'int': 6063} |
| `chromeRenderers` | {'int': 6063} |
| `chromeTabs` | {'int': 6063} |
| `chromeTabsProbedProfiles` | {'int': 6063} |
| `chromeUtilityPssKb` | {'int': 6063} |
| `desktopPssKb` | {'int': 6063} |
| `hostPssKb` | {'int': 6063} |
| `kind` | {'str': 6063} |
| `memAvailableKb` | {'int': 6063} |
| `memTotalKb` | {'int': 6063} |
| `otherPssKb` | {'int': 6063} |
| `processes` | {'int': 6063} |
| `pssFallbackProcesses` | {'int': 6063} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6063} |
| `boundedLogPssKb` | {'int': 6063} |
| `boxNodeOtherPssKb` | {'int': 6063} |
| `cookiePersistPssKb` | {'int': 6063} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6063} |
| `execDaemonWindowProcesses` | {'int': 6063} |
| `execDaemonWindowPssKb` | {'int': 6063} |
| `kind` | {'str': 6063} |
| `playwrightServerPssKb` | {'int': 6063} |
| `playwrightWorkerPssKb` | {'int': 6063} |
| `sandHostPssKb` | {'int': 6063} |
| `sessionSyncPssKb` | {'int': 6063} |
| `supervisorPssKb` | {'int': 6063} |
| `uaGovernorPssKb` | {'int': 6063} |
| `unrecognizedNodeProcesses` | {'int': 6063} |
| `unrecognizedNodePssKb` | {'int': 6063} |
| `webBotAuthPssKb` | {'int': 6063} |
| `windowRouterPssKb` | {'int': 6063} |
| `xfcePanelPssKb` | {'int': 6063} |
| `xvfbPssKb` | {'int': 6063} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1352} |
| `kind` | {'str': 1352} |
| `source` | {'str': 1352} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6063 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
