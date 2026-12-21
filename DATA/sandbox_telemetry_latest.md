# sandbox_telemetry_parse — 2026-12-21 22:50:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6993357 lines=15162
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6824 |
| `process_role_sample` | 6824 |
| `store_fuse_start` | 1502 |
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
| `chromeBrowserPssKb` | {'int': 6824} |
| `chromeGpuPssKb` | {'int': 6824} |
| `chromeOtherPssKb` | {'int': 6824} |
| `chromeProcesses` | {'int': 6824} |
| `chromeProfiles` | {'int': 6824} |
| `chromeRendererMaxPssKb` | {'int': 6824} |
| `chromeRendererPssKb` | {'int': 6824} |
| `chromeRenderers` | {'int': 6824} |
| `chromeTabs` | {'int': 6824} |
| `chromeTabsProbedProfiles` | {'int': 6824} |
| `chromeUtilityPssKb` | {'int': 6824} |
| `desktopPssKb` | {'int': 6824} |
| `hostPssKb` | {'int': 6824} |
| `kind` | {'str': 6824} |
| `memAvailableKb` | {'int': 6824} |
| `memTotalKb` | {'int': 6824} |
| `otherPssKb` | {'int': 6824} |
| `processes` | {'int': 6824} |
| `pssFallbackProcesses` | {'int': 6824} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6824} |
| `boundedLogPssKb` | {'int': 6824} |
| `boxNodeOtherPssKb` | {'int': 6824} |
| `cookiePersistPssKb` | {'int': 6824} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6824} |
| `execDaemonWindowProcesses` | {'int': 6824} |
| `execDaemonWindowPssKb` | {'int': 6824} |
| `kind` | {'str': 6824} |
| `playwrightServerPssKb` | {'int': 6824} |
| `playwrightWorkerPssKb` | {'int': 6824} |
| `sandHostPssKb` | {'int': 6824} |
| `sessionSyncPssKb` | {'int': 6824} |
| `supervisorPssKb` | {'int': 6824} |
| `uaGovernorPssKb` | {'int': 6824} |
| `unrecognizedNodeProcesses` | {'int': 6824} |
| `unrecognizedNodePssKb` | {'int': 6824} |
| `webBotAuthPssKb` | {'int': 6824} |
| `windowRouterPssKb` | {'int': 6824} |
| `xfcePanelPssKb` | {'int': 6824} |
| `xvfbPssKb` | {'int': 6824} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1502} |
| `kind` | {'str': 1502} |
| `source` | {'str': 1502} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6824 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
