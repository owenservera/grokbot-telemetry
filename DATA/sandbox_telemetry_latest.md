# sandbox_telemetry_parse — 2026-12-15 03:42:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2205830 lines=4848
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2153 |
| `process_role_sample` | 2153 |
| `store_fuse_start` | 534 |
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
| `chromeBrowserPssKb` | {'int': 2153} |
| `chromeGpuPssKb` | {'int': 2153} |
| `chromeOtherPssKb` | {'int': 2153} |
| `chromeProcesses` | {'int': 2153} |
| `chromeProfiles` | {'int': 2153} |
| `chromeRendererMaxPssKb` | {'int': 2153} |
| `chromeRendererPssKb` | {'int': 2153} |
| `chromeRenderers` | {'int': 2153} |
| `chromeTabs` | {'int': 2153} |
| `chromeTabsProbedProfiles` | {'int': 2153} |
| `chromeUtilityPssKb` | {'int': 2153} |
| `desktopPssKb` | {'int': 2153} |
| `hostPssKb` | {'int': 2153} |
| `kind` | {'str': 2153} |
| `memAvailableKb` | {'int': 2153} |
| `memTotalKb` | {'int': 2153} |
| `otherPssKb` | {'int': 2153} |
| `processes` | {'int': 2153} |
| `pssFallbackProcesses` | {'int': 2153} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2153} |
| `boundedLogPssKb` | {'int': 2153} |
| `boxNodeOtherPssKb` | {'int': 2153} |
| `cookiePersistPssKb` | {'int': 2153} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2153} |
| `execDaemonWindowProcesses` | {'int': 2153} |
| `execDaemonWindowPssKb` | {'int': 2153} |
| `kind` | {'str': 2153} |
| `playwrightServerPssKb` | {'int': 2153} |
| `playwrightWorkerPssKb` | {'int': 2153} |
| `sandHostPssKb` | {'int': 2153} |
| `sessionSyncPssKb` | {'int': 2153} |
| `supervisorPssKb` | {'int': 2153} |
| `uaGovernorPssKb` | {'int': 2153} |
| `unrecognizedNodeProcesses` | {'int': 2153} |
| `unrecognizedNodePssKb` | {'int': 2153} |
| `webBotAuthPssKb` | {'int': 2153} |
| `windowRouterPssKb` | {'int': 2153} |
| `xfcePanelPssKb` | {'int': 2153} |
| `xvfbPssKb` | {'int': 2153} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 534} |
| `kind` | {'str': 534} |
| `source` | {'str': 534} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2153 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
