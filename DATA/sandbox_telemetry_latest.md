# sandbox_telemetry_parse — 2026-12-15 16:02:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2739389 lines=6009
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2672 |
| `process_role_sample` | 2672 |
| `store_fuse_start` | 657 |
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
| `chromeBrowserPssKb` | {'int': 2672} |
| `chromeGpuPssKb` | {'int': 2672} |
| `chromeOtherPssKb` | {'int': 2672} |
| `chromeProcesses` | {'int': 2672} |
| `chromeProfiles` | {'int': 2672} |
| `chromeRendererMaxPssKb` | {'int': 2672} |
| `chromeRendererPssKb` | {'int': 2672} |
| `chromeRenderers` | {'int': 2672} |
| `chromeTabs` | {'int': 2672} |
| `chromeTabsProbedProfiles` | {'int': 2672} |
| `chromeUtilityPssKb` | {'int': 2672} |
| `desktopPssKb` | {'int': 2672} |
| `hostPssKb` | {'int': 2672} |
| `kind` | {'str': 2672} |
| `memAvailableKb` | {'int': 2672} |
| `memTotalKb` | {'int': 2672} |
| `otherPssKb` | {'int': 2672} |
| `processes` | {'int': 2672} |
| `pssFallbackProcesses` | {'int': 2672} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2672} |
| `boundedLogPssKb` | {'int': 2672} |
| `boxNodeOtherPssKb` | {'int': 2672} |
| `cookiePersistPssKb` | {'int': 2672} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2672} |
| `execDaemonWindowProcesses` | {'int': 2672} |
| `execDaemonWindowPssKb` | {'int': 2672} |
| `kind` | {'str': 2672} |
| `playwrightServerPssKb` | {'int': 2672} |
| `playwrightWorkerPssKb` | {'int': 2672} |
| `sandHostPssKb` | {'int': 2672} |
| `sessionSyncPssKb` | {'int': 2672} |
| `supervisorPssKb` | {'int': 2672} |
| `uaGovernorPssKb` | {'int': 2672} |
| `unrecognizedNodeProcesses` | {'int': 2672} |
| `unrecognizedNodePssKb` | {'int': 2672} |
| `webBotAuthPssKb` | {'int': 2672} |
| `windowRouterPssKb` | {'int': 2672} |
| `xfcePanelPssKb` | {'int': 2672} |
| `xvfbPssKb` | {'int': 2672} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 657} |
| `kind` | {'str': 657} |
| `source` | {'str': 657} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2672 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
