# sandbox_telemetry_parse — 2026-12-14 16:25:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1736331 lines=3830
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1696 |
| `process_role_sample` | 1696 |
| `store_fuse_start` | 430 |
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
| `chromeBrowserPssKb` | {'int': 1696} |
| `chromeGpuPssKb` | {'int': 1696} |
| `chromeOtherPssKb` | {'int': 1696} |
| `chromeProcesses` | {'int': 1696} |
| `chromeProfiles` | {'int': 1696} |
| `chromeRendererMaxPssKb` | {'int': 1696} |
| `chromeRendererPssKb` | {'int': 1696} |
| `chromeRenderers` | {'int': 1696} |
| `chromeTabs` | {'int': 1696} |
| `chromeTabsProbedProfiles` | {'int': 1696} |
| `chromeUtilityPssKb` | {'int': 1696} |
| `desktopPssKb` | {'int': 1696} |
| `hostPssKb` | {'int': 1696} |
| `kind` | {'str': 1696} |
| `memAvailableKb` | {'int': 1696} |
| `memTotalKb` | {'int': 1696} |
| `otherPssKb` | {'int': 1696} |
| `processes` | {'int': 1696} |
| `pssFallbackProcesses` | {'int': 1696} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1696} |
| `boundedLogPssKb` | {'int': 1696} |
| `boxNodeOtherPssKb` | {'int': 1696} |
| `cookiePersistPssKb` | {'int': 1696} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1696} |
| `execDaemonWindowProcesses` | {'int': 1696} |
| `execDaemonWindowPssKb` | {'int': 1696} |
| `kind` | {'str': 1696} |
| `playwrightServerPssKb` | {'int': 1696} |
| `playwrightWorkerPssKb` | {'int': 1696} |
| `sandHostPssKb` | {'int': 1696} |
| `sessionSyncPssKb` | {'int': 1696} |
| `supervisorPssKb` | {'int': 1696} |
| `uaGovernorPssKb` | {'int': 1696} |
| `unrecognizedNodeProcesses` | {'int': 1696} |
| `unrecognizedNodePssKb` | {'int': 1696} |
| `webBotAuthPssKb` | {'int': 1696} |
| `windowRouterPssKb` | {'int': 1696} |
| `xfcePanelPssKb` | {'int': 1696} |
| `xvfbPssKb` | {'int': 1696} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 430} |
| `kind` | {'str': 430} |
| `source` | {'str': 430} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1696 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
