# sandbox_telemetry_parse — 2026-12-17 13:38:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4794702 lines=10412
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4675 |
| `process_role_sample` | 4675 |
| `store_fuse_start` | 1052 |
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
| `chromeBrowserPssKb` | {'int': 4675} |
| `chromeGpuPssKb` | {'int': 4675} |
| `chromeOtherPssKb` | {'int': 4675} |
| `chromeProcesses` | {'int': 4675} |
| `chromeProfiles` | {'int': 4675} |
| `chromeRendererMaxPssKb` | {'int': 4675} |
| `chromeRendererPssKb` | {'int': 4675} |
| `chromeRenderers` | {'int': 4675} |
| `chromeTabs` | {'int': 4675} |
| `chromeTabsProbedProfiles` | {'int': 4675} |
| `chromeUtilityPssKb` | {'int': 4675} |
| `desktopPssKb` | {'int': 4675} |
| `hostPssKb` | {'int': 4675} |
| `kind` | {'str': 4675} |
| `memAvailableKb` | {'int': 4675} |
| `memTotalKb` | {'int': 4675} |
| `otherPssKb` | {'int': 4675} |
| `processes` | {'int': 4675} |
| `pssFallbackProcesses` | {'int': 4675} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4675} |
| `boundedLogPssKb` | {'int': 4675} |
| `boxNodeOtherPssKb` | {'int': 4675} |
| `cookiePersistPssKb` | {'int': 4675} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4675} |
| `execDaemonWindowProcesses` | {'int': 4675} |
| `execDaemonWindowPssKb` | {'int': 4675} |
| `kind` | {'str': 4675} |
| `playwrightServerPssKb` | {'int': 4675} |
| `playwrightWorkerPssKb` | {'int': 4675} |
| `sandHostPssKb` | {'int': 4675} |
| `sessionSyncPssKb` | {'int': 4675} |
| `supervisorPssKb` | {'int': 4675} |
| `uaGovernorPssKb` | {'int': 4675} |
| `unrecognizedNodeProcesses` | {'int': 4675} |
| `unrecognizedNodePssKb` | {'int': 4675} |
| `webBotAuthPssKb` | {'int': 4675} |
| `windowRouterPssKb` | {'int': 4675} |
| `xfcePanelPssKb` | {'int': 4675} |
| `xvfbPssKb` | {'int': 4675} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1052} |
| `kind` | {'str': 1052} |
| `source` | {'str': 1052} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4675 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
