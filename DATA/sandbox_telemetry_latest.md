# sandbox_telemetry_parse — 2026-12-15 13:29:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2631508 lines=5775
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2567 |
| `process_role_sample` | 2567 |
| `store_fuse_start` | 633 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2567} |
| `chromeGpuPssKb` | {'int': 2567} |
| `chromeOtherPssKb` | {'int': 2567} |
| `chromeProcesses` | {'int': 2567} |
| `chromeProfiles` | {'int': 2567} |
| `chromeRendererMaxPssKb` | {'int': 2567} |
| `chromeRendererPssKb` | {'int': 2567} |
| `chromeRenderers` | {'int': 2567} |
| `chromeTabs` | {'int': 2567} |
| `chromeTabsProbedProfiles` | {'int': 2567} |
| `chromeUtilityPssKb` | {'int': 2567} |
| `desktopPssKb` | {'int': 2567} |
| `hostPssKb` | {'int': 2567} |
| `kind` | {'str': 2567} |
| `memAvailableKb` | {'int': 2567} |
| `memTotalKb` | {'int': 2567} |
| `otherPssKb` | {'int': 2567} |
| `processes` | {'int': 2567} |
| `pssFallbackProcesses` | {'int': 2567} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2567} |
| `boundedLogPssKb` | {'int': 2567} |
| `boxNodeOtherPssKb` | {'int': 2567} |
| `cookiePersistPssKb` | {'int': 2567} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2567} |
| `execDaemonWindowProcesses` | {'int': 2567} |
| `execDaemonWindowPssKb` | {'int': 2567} |
| `kind` | {'str': 2567} |
| `playwrightServerPssKb` | {'int': 2567} |
| `playwrightWorkerPssKb` | {'int': 2567} |
| `sandHostPssKb` | {'int': 2567} |
| `sessionSyncPssKb` | {'int': 2567} |
| `supervisorPssKb` | {'int': 2567} |
| `uaGovernorPssKb` | {'int': 2567} |
| `unrecognizedNodeProcesses` | {'int': 2567} |
| `unrecognizedNodePssKb` | {'int': 2567} |
| `webBotAuthPssKb` | {'int': 2567} |
| `windowRouterPssKb` | {'int': 2567} |
| `xfcePanelPssKb` | {'int': 2567} |
| `xvfbPssKb` | {'int': 2567} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 633} |
| `kind` | {'str': 633} |
| `source` | {'str': 633} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2567 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
