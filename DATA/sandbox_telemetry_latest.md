# sandbox_telemetry_parse — 2026-12-22 12:57:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7574128 lines=16431
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7390 |
| `process_role_sample` | 7390 |
| `store_fuse_start` | 1639 |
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
| `chromeBrowserPssKb` | {'int': 7390} |
| `chromeGpuPssKb` | {'int': 7390} |
| `chromeOtherPssKb` | {'int': 7390} |
| `chromeProcesses` | {'int': 7390} |
| `chromeProfiles` | {'int': 7390} |
| `chromeRendererMaxPssKb` | {'int': 7390} |
| `chromeRendererPssKb` | {'int': 7390} |
| `chromeRenderers` | {'int': 7390} |
| `chromeTabs` | {'int': 7390} |
| `chromeTabsProbedProfiles` | {'int': 7390} |
| `chromeUtilityPssKb` | {'int': 7390} |
| `desktopPssKb` | {'int': 7390} |
| `hostPssKb` | {'int': 7390} |
| `kind` | {'str': 7390} |
| `memAvailableKb` | {'int': 7390} |
| `memTotalKb` | {'int': 7390} |
| `otherPssKb` | {'int': 7390} |
| `processes` | {'int': 7390} |
| `pssFallbackProcesses` | {'int': 7390} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7390} |
| `boundedLogPssKb` | {'int': 7390} |
| `boxNodeOtherPssKb` | {'int': 7390} |
| `cookiePersistPssKb` | {'int': 7390} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7390} |
| `execDaemonWindowProcesses` | {'int': 7390} |
| `execDaemonWindowPssKb` | {'int': 7390} |
| `kind` | {'str': 7390} |
| `playwrightServerPssKb` | {'int': 7390} |
| `playwrightWorkerPssKb` | {'int': 7390} |
| `sandHostPssKb` | {'int': 7390} |
| `sessionSyncPssKb` | {'int': 7390} |
| `supervisorPssKb` | {'int': 7390} |
| `uaGovernorPssKb` | {'int': 7390} |
| `unrecognizedNodeProcesses` | {'int': 7390} |
| `unrecognizedNodePssKb` | {'int': 7390} |
| `webBotAuthPssKb` | {'int': 7390} |
| `windowRouterPssKb` | {'int': 7390} |
| `xfcePanelPssKb` | {'int': 7390} |
| `xvfbPssKb` | {'int': 7390} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1639} |
| `kind` | {'str': 1639} |
| `source` | {'str': 1639} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7390 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
