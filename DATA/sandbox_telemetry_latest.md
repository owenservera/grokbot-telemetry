# sandbox_telemetry_parse — 2026-12-15 05:24:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2285778 lines=5019
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2231 |
| `process_role_sample` | 2231 |
| `store_fuse_start` | 549 |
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
| `chromeBrowserPssKb` | {'int': 2231} |
| `chromeGpuPssKb` | {'int': 2231} |
| `chromeOtherPssKb` | {'int': 2231} |
| `chromeProcesses` | {'int': 2231} |
| `chromeProfiles` | {'int': 2231} |
| `chromeRendererMaxPssKb` | {'int': 2231} |
| `chromeRendererPssKb` | {'int': 2231} |
| `chromeRenderers` | {'int': 2231} |
| `chromeTabs` | {'int': 2231} |
| `chromeTabsProbedProfiles` | {'int': 2231} |
| `chromeUtilityPssKb` | {'int': 2231} |
| `desktopPssKb` | {'int': 2231} |
| `hostPssKb` | {'int': 2231} |
| `kind` | {'str': 2231} |
| `memAvailableKb` | {'int': 2231} |
| `memTotalKb` | {'int': 2231} |
| `otherPssKb` | {'int': 2231} |
| `processes` | {'int': 2231} |
| `pssFallbackProcesses` | {'int': 2231} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2231} |
| `boundedLogPssKb` | {'int': 2231} |
| `boxNodeOtherPssKb` | {'int': 2231} |
| `cookiePersistPssKb` | {'int': 2231} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2231} |
| `execDaemonWindowProcesses` | {'int': 2231} |
| `execDaemonWindowPssKb` | {'int': 2231} |
| `kind` | {'str': 2231} |
| `playwrightServerPssKb` | {'int': 2231} |
| `playwrightWorkerPssKb` | {'int': 2231} |
| `sandHostPssKb` | {'int': 2231} |
| `sessionSyncPssKb` | {'int': 2231} |
| `supervisorPssKb` | {'int': 2231} |
| `uaGovernorPssKb` | {'int': 2231} |
| `unrecognizedNodeProcesses` | {'int': 2231} |
| `unrecognizedNodePssKb` | {'int': 2231} |
| `webBotAuthPssKb` | {'int': 2231} |
| `windowRouterPssKb` | {'int': 2231} |
| `xfcePanelPssKb` | {'int': 2231} |
| `xvfbPssKb` | {'int': 2231} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 549} |
| `kind` | {'str': 549} |
| `source` | {'str': 549} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2231 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
