# sandbox_telemetry_parse — 2026-12-15 16:14:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2747694 lines=6028
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2680 |
| `process_role_sample` | 2680 |
| `store_fuse_start` | 660 |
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
| `chromeBrowserPssKb` | {'int': 2680} |
| `chromeGpuPssKb` | {'int': 2680} |
| `chromeOtherPssKb` | {'int': 2680} |
| `chromeProcesses` | {'int': 2680} |
| `chromeProfiles` | {'int': 2680} |
| `chromeRendererMaxPssKb` | {'int': 2680} |
| `chromeRendererPssKb` | {'int': 2680} |
| `chromeRenderers` | {'int': 2680} |
| `chromeTabs` | {'int': 2680} |
| `chromeTabsProbedProfiles` | {'int': 2680} |
| `chromeUtilityPssKb` | {'int': 2680} |
| `desktopPssKb` | {'int': 2680} |
| `hostPssKb` | {'int': 2680} |
| `kind` | {'str': 2680} |
| `memAvailableKb` | {'int': 2680} |
| `memTotalKb` | {'int': 2680} |
| `otherPssKb` | {'int': 2680} |
| `processes` | {'int': 2680} |
| `pssFallbackProcesses` | {'int': 2680} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2680} |
| `boundedLogPssKb` | {'int': 2680} |
| `boxNodeOtherPssKb` | {'int': 2680} |
| `cookiePersistPssKb` | {'int': 2680} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2680} |
| `execDaemonWindowProcesses` | {'int': 2680} |
| `execDaemonWindowPssKb` | {'int': 2680} |
| `kind` | {'str': 2680} |
| `playwrightServerPssKb` | {'int': 2680} |
| `playwrightWorkerPssKb` | {'int': 2680} |
| `sandHostPssKb` | {'int': 2680} |
| `sessionSyncPssKb` | {'int': 2680} |
| `supervisorPssKb` | {'int': 2680} |
| `uaGovernorPssKb` | {'int': 2680} |
| `unrecognizedNodeProcesses` | {'int': 2680} |
| `unrecognizedNodePssKb` | {'int': 2680} |
| `webBotAuthPssKb` | {'int': 2680} |
| `windowRouterPssKb` | {'int': 2680} |
| `xfcePanelPssKb` | {'int': 2680} |
| `xvfbPssKb` | {'int': 2680} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 660} |
| `kind` | {'str': 660} |
| `source` | {'str': 660} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2680 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
