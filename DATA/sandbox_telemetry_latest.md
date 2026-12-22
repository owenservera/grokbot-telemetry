# sandbox_telemetry_parse — 2026-12-22 14:01:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7621173 lines=16530
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7436 |
| `process_role_sample` | 7436 |
| `store_fuse_start` | 1646 |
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
| `chromeBrowserPssKb` | {'int': 7436} |
| `chromeGpuPssKb` | {'int': 7436} |
| `chromeOtherPssKb` | {'int': 7436} |
| `chromeProcesses` | {'int': 7436} |
| `chromeProfiles` | {'int': 7436} |
| `chromeRendererMaxPssKb` | {'int': 7436} |
| `chromeRendererPssKb` | {'int': 7436} |
| `chromeRenderers` | {'int': 7436} |
| `chromeTabs` | {'int': 7436} |
| `chromeTabsProbedProfiles` | {'int': 7436} |
| `chromeUtilityPssKb` | {'int': 7436} |
| `desktopPssKb` | {'int': 7436} |
| `hostPssKb` | {'int': 7436} |
| `kind` | {'str': 7436} |
| `memAvailableKb` | {'int': 7436} |
| `memTotalKb` | {'int': 7436} |
| `otherPssKb` | {'int': 7436} |
| `processes` | {'int': 7436} |
| `pssFallbackProcesses` | {'int': 7436} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7436} |
| `boundedLogPssKb` | {'int': 7436} |
| `boxNodeOtherPssKb` | {'int': 7436} |
| `cookiePersistPssKb` | {'int': 7436} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7436} |
| `execDaemonWindowProcesses` | {'int': 7436} |
| `execDaemonWindowPssKb` | {'int': 7436} |
| `kind` | {'str': 7436} |
| `playwrightServerPssKb` | {'int': 7436} |
| `playwrightWorkerPssKb` | {'int': 7436} |
| `sandHostPssKb` | {'int': 7436} |
| `sessionSyncPssKb` | {'int': 7436} |
| `supervisorPssKb` | {'int': 7436} |
| `uaGovernorPssKb` | {'int': 7436} |
| `unrecognizedNodeProcesses` | {'int': 7436} |
| `unrecognizedNodePssKb` | {'int': 7436} |
| `webBotAuthPssKb` | {'int': 7436} |
| `windowRouterPssKb` | {'int': 7436} |
| `xfcePanelPssKb` | {'int': 7436} |
| `xvfbPssKb` | {'int': 7436} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1646} |
| `kind` | {'str': 1646} |
| `source` | {'str': 1646} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7436 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
