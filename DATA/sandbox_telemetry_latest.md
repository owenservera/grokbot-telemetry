# sandbox_telemetry_parse — 2026-12-15 10:26:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2494903 lines=5479
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2434 |
| `process_role_sample` | 2434 |
| `store_fuse_start` | 603 |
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
| `chromeBrowserPssKb` | {'int': 2434} |
| `chromeGpuPssKb` | {'int': 2434} |
| `chromeOtherPssKb` | {'int': 2434} |
| `chromeProcesses` | {'int': 2434} |
| `chromeProfiles` | {'int': 2434} |
| `chromeRendererMaxPssKb` | {'int': 2434} |
| `chromeRendererPssKb` | {'int': 2434} |
| `chromeRenderers` | {'int': 2434} |
| `chromeTabs` | {'int': 2434} |
| `chromeTabsProbedProfiles` | {'int': 2434} |
| `chromeUtilityPssKb` | {'int': 2434} |
| `desktopPssKb` | {'int': 2434} |
| `hostPssKb` | {'int': 2434} |
| `kind` | {'str': 2434} |
| `memAvailableKb` | {'int': 2434} |
| `memTotalKb` | {'int': 2434} |
| `otherPssKb` | {'int': 2434} |
| `processes` | {'int': 2434} |
| `pssFallbackProcesses` | {'int': 2434} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2434} |
| `boundedLogPssKb` | {'int': 2434} |
| `boxNodeOtherPssKb` | {'int': 2434} |
| `cookiePersistPssKb` | {'int': 2434} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2434} |
| `execDaemonWindowProcesses` | {'int': 2434} |
| `execDaemonWindowPssKb` | {'int': 2434} |
| `kind` | {'str': 2434} |
| `playwrightServerPssKb` | {'int': 2434} |
| `playwrightWorkerPssKb` | {'int': 2434} |
| `sandHostPssKb` | {'int': 2434} |
| `sessionSyncPssKb` | {'int': 2434} |
| `supervisorPssKb` | {'int': 2434} |
| `uaGovernorPssKb` | {'int': 2434} |
| `unrecognizedNodeProcesses` | {'int': 2434} |
| `unrecognizedNodePssKb` | {'int': 2434} |
| `webBotAuthPssKb` | {'int': 2434} |
| `windowRouterPssKb` | {'int': 2434} |
| `xfcePanelPssKb` | {'int': 2434} |
| `xvfbPssKb` | {'int': 2434} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 603} |
| `kind` | {'str': 603} |
| `source` | {'str': 603} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2434 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
