# sandbox_telemetry_parse — 2026-12-22 07:09:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7345387 lines=15930
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7168 |
| `process_role_sample` | 7168 |
| `store_fuse_start` | 1582 |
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
| `chromeBrowserPssKb` | {'int': 7168} |
| `chromeGpuPssKb` | {'int': 7168} |
| `chromeOtherPssKb` | {'int': 7168} |
| `chromeProcesses` | {'int': 7168} |
| `chromeProfiles` | {'int': 7168} |
| `chromeRendererMaxPssKb` | {'int': 7168} |
| `chromeRendererPssKb` | {'int': 7168} |
| `chromeRenderers` | {'int': 7168} |
| `chromeTabs` | {'int': 7168} |
| `chromeTabsProbedProfiles` | {'int': 7168} |
| `chromeUtilityPssKb` | {'int': 7168} |
| `desktopPssKb` | {'int': 7168} |
| `hostPssKb` | {'int': 7168} |
| `kind` | {'str': 7168} |
| `memAvailableKb` | {'int': 7168} |
| `memTotalKb` | {'int': 7168} |
| `otherPssKb` | {'int': 7168} |
| `processes` | {'int': 7168} |
| `pssFallbackProcesses` | {'int': 7168} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7168} |
| `boundedLogPssKb` | {'int': 7168} |
| `boxNodeOtherPssKb` | {'int': 7168} |
| `cookiePersistPssKb` | {'int': 7168} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7168} |
| `execDaemonWindowProcesses` | {'int': 7168} |
| `execDaemonWindowPssKb` | {'int': 7168} |
| `kind` | {'str': 7168} |
| `playwrightServerPssKb` | {'int': 7168} |
| `playwrightWorkerPssKb` | {'int': 7168} |
| `sandHostPssKb` | {'int': 7168} |
| `sessionSyncPssKb` | {'int': 7168} |
| `supervisorPssKb` | {'int': 7168} |
| `uaGovernorPssKb` | {'int': 7168} |
| `unrecognizedNodeProcesses` | {'int': 7168} |
| `unrecognizedNodePssKb` | {'int': 7168} |
| `webBotAuthPssKb` | {'int': 7168} |
| `windowRouterPssKb` | {'int': 7168} |
| `xfcePanelPssKb` | {'int': 7168} |
| `xvfbPssKb` | {'int': 7168} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1582} |
| `kind` | {'str': 1582} |
| `source` | {'str': 1582} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7168 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
