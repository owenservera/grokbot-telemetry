# sandbox_telemetry_parse — 2026-12-14 22:51:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1994742 lines=4396
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1947 |
| `process_role_sample` | 1947 |
| `store_fuse_start` | 494 |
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
| `chromeBrowserPssKb` | {'int': 1947} |
| `chromeGpuPssKb` | {'int': 1947} |
| `chromeOtherPssKb` | {'int': 1947} |
| `chromeProcesses` | {'int': 1947} |
| `chromeProfiles` | {'int': 1947} |
| `chromeRendererMaxPssKb` | {'int': 1947} |
| `chromeRendererPssKb` | {'int': 1947} |
| `chromeRenderers` | {'int': 1947} |
| `chromeTabs` | {'int': 1947} |
| `chromeTabsProbedProfiles` | {'int': 1947} |
| `chromeUtilityPssKb` | {'int': 1947} |
| `desktopPssKb` | {'int': 1947} |
| `hostPssKb` | {'int': 1947} |
| `kind` | {'str': 1947} |
| `memAvailableKb` | {'int': 1947} |
| `memTotalKb` | {'int': 1947} |
| `otherPssKb` | {'int': 1947} |
| `processes` | {'int': 1947} |
| `pssFallbackProcesses` | {'int': 1947} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1947} |
| `boundedLogPssKb` | {'int': 1947} |
| `boxNodeOtherPssKb` | {'int': 1947} |
| `cookiePersistPssKb` | {'int': 1947} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1947} |
| `execDaemonWindowProcesses` | {'int': 1947} |
| `execDaemonWindowPssKb` | {'int': 1947} |
| `kind` | {'str': 1947} |
| `playwrightServerPssKb` | {'int': 1947} |
| `playwrightWorkerPssKb` | {'int': 1947} |
| `sandHostPssKb` | {'int': 1947} |
| `sessionSyncPssKb` | {'int': 1947} |
| `supervisorPssKb` | {'int': 1947} |
| `uaGovernorPssKb` | {'int': 1947} |
| `unrecognizedNodeProcesses` | {'int': 1947} |
| `unrecognizedNodePssKb` | {'int': 1947} |
| `webBotAuthPssKb` | {'int': 1947} |
| `windowRouterPssKb` | {'int': 1947} |
| `xfcePanelPssKb` | {'int': 1947} |
| `xvfbPssKb` | {'int': 1947} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 494} |
| `kind` | {'str': 494} |
| `source` | {'str': 494} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1947 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
