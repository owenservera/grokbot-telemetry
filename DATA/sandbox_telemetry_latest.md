# sandbox_telemetry_parse — 2026-12-15 06:00:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2311563 lines=5076
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2256 |
| `process_role_sample` | 2256 |
| `store_fuse_start` | 556 |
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
| `chromeBrowserPssKb` | {'int': 2256} |
| `chromeGpuPssKb` | {'int': 2256} |
| `chromeOtherPssKb` | {'int': 2256} |
| `chromeProcesses` | {'int': 2256} |
| `chromeProfiles` | {'int': 2256} |
| `chromeRendererMaxPssKb` | {'int': 2256} |
| `chromeRendererPssKb` | {'int': 2256} |
| `chromeRenderers` | {'int': 2256} |
| `chromeTabs` | {'int': 2256} |
| `chromeTabsProbedProfiles` | {'int': 2256} |
| `chromeUtilityPssKb` | {'int': 2256} |
| `desktopPssKb` | {'int': 2256} |
| `hostPssKb` | {'int': 2256} |
| `kind` | {'str': 2256} |
| `memAvailableKb` | {'int': 2256} |
| `memTotalKb` | {'int': 2256} |
| `otherPssKb` | {'int': 2256} |
| `processes` | {'int': 2256} |
| `pssFallbackProcesses` | {'int': 2256} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2256} |
| `boundedLogPssKb` | {'int': 2256} |
| `boxNodeOtherPssKb` | {'int': 2256} |
| `cookiePersistPssKb` | {'int': 2256} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2256} |
| `execDaemonWindowProcesses` | {'int': 2256} |
| `execDaemonWindowPssKb` | {'int': 2256} |
| `kind` | {'str': 2256} |
| `playwrightServerPssKb` | {'int': 2256} |
| `playwrightWorkerPssKb` | {'int': 2256} |
| `sandHostPssKb` | {'int': 2256} |
| `sessionSyncPssKb` | {'int': 2256} |
| `supervisorPssKb` | {'int': 2256} |
| `uaGovernorPssKb` | {'int': 2256} |
| `unrecognizedNodeProcesses` | {'int': 2256} |
| `unrecognizedNodePssKb` | {'int': 2256} |
| `webBotAuthPssKb` | {'int': 2256} |
| `windowRouterPssKb` | {'int': 2256} |
| `xfcePanelPssKb` | {'int': 2256} |
| `xvfbPssKb` | {'int': 2256} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 556} |
| `kind` | {'str': 556} |
| `source` | {'str': 556} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2256 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
