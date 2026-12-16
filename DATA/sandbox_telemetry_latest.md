# sandbox_telemetry_parse — 2026-12-16 13:59:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3688685 lines=8055
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3596 |
| `process_role_sample` | 3596 |
| `store_fuse_start` | 853 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 3596} |
| `chromeGpuPssKb` | {'int': 3596} |
| `chromeOtherPssKb` | {'int': 3596} |
| `chromeProcesses` | {'int': 3596} |
| `chromeProfiles` | {'int': 3596} |
| `chromeRendererMaxPssKb` | {'int': 3596} |
| `chromeRendererPssKb` | {'int': 3596} |
| `chromeRenderers` | {'int': 3596} |
| `chromeTabs` | {'int': 3596} |
| `chromeTabsProbedProfiles` | {'int': 3596} |
| `chromeUtilityPssKb` | {'int': 3596} |
| `desktopPssKb` | {'int': 3596} |
| `hostPssKb` | {'int': 3596} |
| `kind` | {'str': 3596} |
| `memAvailableKb` | {'int': 3596} |
| `memTotalKb` | {'int': 3596} |
| `otherPssKb` | {'int': 3596} |
| `processes` | {'int': 3596} |
| `pssFallbackProcesses` | {'int': 3596} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3596} |
| `boundedLogPssKb` | {'int': 3596} |
| `boxNodeOtherPssKb` | {'int': 3596} |
| `cookiePersistPssKb` | {'int': 3596} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3596} |
| `execDaemonWindowProcesses` | {'int': 3596} |
| `execDaemonWindowPssKb` | {'int': 3596} |
| `kind` | {'str': 3596} |
| `playwrightServerPssKb` | {'int': 3596} |
| `playwrightWorkerPssKb` | {'int': 3596} |
| `sandHostPssKb` | {'int': 3596} |
| `sessionSyncPssKb` | {'int': 3596} |
| `supervisorPssKb` | {'int': 3596} |
| `uaGovernorPssKb` | {'int': 3596} |
| `unrecognizedNodeProcesses` | {'int': 3596} |
| `unrecognizedNodePssKb` | {'int': 3596} |
| `webBotAuthPssKb` | {'int': 3596} |
| `windowRouterPssKb` | {'int': 3596} |
| `xfcePanelPssKb` | {'int': 3596} |
| `xvfbPssKb` | {'int': 3596} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 853} |
| `kind` | {'str': 853} |
| `source` | {'str': 853} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3596 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
