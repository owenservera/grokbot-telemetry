# sandbox_telemetry_parse — 2026-12-15 09:12:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2443343 lines=5365
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2384 |
| `process_role_sample` | 2384 |
| `store_fuse_start` | 589 |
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
| `chromeBrowserPssKb` | {'int': 2384} |
| `chromeGpuPssKb` | {'int': 2384} |
| `chromeOtherPssKb` | {'int': 2384} |
| `chromeProcesses` | {'int': 2384} |
| `chromeProfiles` | {'int': 2384} |
| `chromeRendererMaxPssKb` | {'int': 2384} |
| `chromeRendererPssKb` | {'int': 2384} |
| `chromeRenderers` | {'int': 2384} |
| `chromeTabs` | {'int': 2384} |
| `chromeTabsProbedProfiles` | {'int': 2384} |
| `chromeUtilityPssKb` | {'int': 2384} |
| `desktopPssKb` | {'int': 2384} |
| `hostPssKb` | {'int': 2384} |
| `kind` | {'str': 2384} |
| `memAvailableKb` | {'int': 2384} |
| `memTotalKb` | {'int': 2384} |
| `otherPssKb` | {'int': 2384} |
| `processes` | {'int': 2384} |
| `pssFallbackProcesses` | {'int': 2384} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2384} |
| `boundedLogPssKb` | {'int': 2384} |
| `boxNodeOtherPssKb` | {'int': 2384} |
| `cookiePersistPssKb` | {'int': 2384} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2384} |
| `execDaemonWindowProcesses` | {'int': 2384} |
| `execDaemonWindowPssKb` | {'int': 2384} |
| `kind` | {'str': 2384} |
| `playwrightServerPssKb` | {'int': 2384} |
| `playwrightWorkerPssKb` | {'int': 2384} |
| `sandHostPssKb` | {'int': 2384} |
| `sessionSyncPssKb` | {'int': 2384} |
| `supervisorPssKb` | {'int': 2384} |
| `uaGovernorPssKb` | {'int': 2384} |
| `unrecognizedNodeProcesses` | {'int': 2384} |
| `unrecognizedNodePssKb` | {'int': 2384} |
| `webBotAuthPssKb` | {'int': 2384} |
| `windowRouterPssKb` | {'int': 2384} |
| `xfcePanelPssKb` | {'int': 2384} |
| `xvfbPssKb` | {'int': 2384} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 589} |
| `kind` | {'str': 589} |
| `source` | {'str': 589} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2384 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
