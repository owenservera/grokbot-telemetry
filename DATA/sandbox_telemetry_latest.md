# sandbox_telemetry_parse — 2026-12-23 04:28:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8204797 lines=17801
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8003 |
| `process_role_sample` | 8003 |
| `store_fuse_start` | 1783 |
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
| `chromeBrowserPssKb` | {'int': 8003} |
| `chromeGpuPssKb` | {'int': 8003} |
| `chromeOtherPssKb` | {'int': 8003} |
| `chromeProcesses` | {'int': 8003} |
| `chromeProfiles` | {'int': 8003} |
| `chromeRendererMaxPssKb` | {'int': 8003} |
| `chromeRendererPssKb` | {'int': 8003} |
| `chromeRenderers` | {'int': 8003} |
| `chromeTabs` | {'int': 8003} |
| `chromeTabsProbedProfiles` | {'int': 8003} |
| `chromeUtilityPssKb` | {'int': 8003} |
| `desktopPssKb` | {'int': 8003} |
| `hostPssKb` | {'int': 8003} |
| `kind` | {'str': 8003} |
| `memAvailableKb` | {'int': 8003} |
| `memTotalKb` | {'int': 8003} |
| `otherPssKb` | {'int': 8003} |
| `processes` | {'int': 8003} |
| `pssFallbackProcesses` | {'int': 8003} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8003} |
| `boundedLogPssKb` | {'int': 8003} |
| `boxNodeOtherPssKb` | {'int': 8003} |
| `cookiePersistPssKb` | {'int': 8003} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8003} |
| `execDaemonWindowProcesses` | {'int': 8003} |
| `execDaemonWindowPssKb` | {'int': 8003} |
| `kind` | {'str': 8003} |
| `playwrightServerPssKb` | {'int': 8003} |
| `playwrightWorkerPssKb` | {'int': 8003} |
| `sandHostPssKb` | {'int': 8003} |
| `sessionSyncPssKb` | {'int': 8003} |
| `supervisorPssKb` | {'int': 8003} |
| `uaGovernorPssKb` | {'int': 8003} |
| `unrecognizedNodeProcesses` | {'int': 8003} |
| `unrecognizedNodePssKb` | {'int': 8003} |
| `webBotAuthPssKb` | {'int': 8003} |
| `windowRouterPssKb` | {'int': 8003} |
| `xfcePanelPssKb` | {'int': 8003} |
| `xvfbPssKb` | {'int': 8003} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1783} |
| `kind` | {'str': 1783} |
| `source` | {'str': 1783} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8003 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
