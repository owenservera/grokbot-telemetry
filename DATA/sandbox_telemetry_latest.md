# sandbox_telemetry_parse — 2026-12-15 05:33:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2293941 lines=5036
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2239 |
| `process_role_sample` | 2239 |
| `store_fuse_start` | 550 |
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
| `chromeBrowserPssKb` | {'int': 2239} |
| `chromeGpuPssKb` | {'int': 2239} |
| `chromeOtherPssKb` | {'int': 2239} |
| `chromeProcesses` | {'int': 2239} |
| `chromeProfiles` | {'int': 2239} |
| `chromeRendererMaxPssKb` | {'int': 2239} |
| `chromeRendererPssKb` | {'int': 2239} |
| `chromeRenderers` | {'int': 2239} |
| `chromeTabs` | {'int': 2239} |
| `chromeTabsProbedProfiles` | {'int': 2239} |
| `chromeUtilityPssKb` | {'int': 2239} |
| `desktopPssKb` | {'int': 2239} |
| `hostPssKb` | {'int': 2239} |
| `kind` | {'str': 2239} |
| `memAvailableKb` | {'int': 2239} |
| `memTotalKb` | {'int': 2239} |
| `otherPssKb` | {'int': 2239} |
| `processes` | {'int': 2239} |
| `pssFallbackProcesses` | {'int': 2239} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2239} |
| `boundedLogPssKb` | {'int': 2239} |
| `boxNodeOtherPssKb` | {'int': 2239} |
| `cookiePersistPssKb` | {'int': 2239} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2239} |
| `execDaemonWindowProcesses` | {'int': 2239} |
| `execDaemonWindowPssKb` | {'int': 2239} |
| `kind` | {'str': 2239} |
| `playwrightServerPssKb` | {'int': 2239} |
| `playwrightWorkerPssKb` | {'int': 2239} |
| `sandHostPssKb` | {'int': 2239} |
| `sessionSyncPssKb` | {'int': 2239} |
| `supervisorPssKb` | {'int': 2239} |
| `uaGovernorPssKb` | {'int': 2239} |
| `unrecognizedNodeProcesses` | {'int': 2239} |
| `unrecognizedNodePssKb` | {'int': 2239} |
| `webBotAuthPssKb` | {'int': 2239} |
| `windowRouterPssKb` | {'int': 2239} |
| `xfcePanelPssKb` | {'int': 2239} |
| `xvfbPssKb` | {'int': 2239} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 550} |
| `kind` | {'str': 550} |
| `source` | {'str': 550} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2239 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
