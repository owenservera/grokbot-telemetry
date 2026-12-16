# sandbox_telemetry_parse — 2026-12-16 10:17:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3531620 lines=7718
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3443 |
| `process_role_sample` | 3443 |
| `store_fuse_start` | 822 |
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
| `chromeBrowserPssKb` | {'int': 3443} |
| `chromeGpuPssKb` | {'int': 3443} |
| `chromeOtherPssKb` | {'int': 3443} |
| `chromeProcesses` | {'int': 3443} |
| `chromeProfiles` | {'int': 3443} |
| `chromeRendererMaxPssKb` | {'int': 3443} |
| `chromeRendererPssKb` | {'int': 3443} |
| `chromeRenderers` | {'int': 3443} |
| `chromeTabs` | {'int': 3443} |
| `chromeTabsProbedProfiles` | {'int': 3443} |
| `chromeUtilityPssKb` | {'int': 3443} |
| `desktopPssKb` | {'int': 3443} |
| `hostPssKb` | {'int': 3443} |
| `kind` | {'str': 3443} |
| `memAvailableKb` | {'int': 3443} |
| `memTotalKb` | {'int': 3443} |
| `otherPssKb` | {'int': 3443} |
| `processes` | {'int': 3443} |
| `pssFallbackProcesses` | {'int': 3443} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3443} |
| `boundedLogPssKb` | {'int': 3443} |
| `boxNodeOtherPssKb` | {'int': 3443} |
| `cookiePersistPssKb` | {'int': 3443} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3443} |
| `execDaemonWindowProcesses` | {'int': 3443} |
| `execDaemonWindowPssKb` | {'int': 3443} |
| `kind` | {'str': 3443} |
| `playwrightServerPssKb` | {'int': 3443} |
| `playwrightWorkerPssKb` | {'int': 3443} |
| `sandHostPssKb` | {'int': 3443} |
| `sessionSyncPssKb` | {'int': 3443} |
| `supervisorPssKb` | {'int': 3443} |
| `uaGovernorPssKb` | {'int': 3443} |
| `unrecognizedNodeProcesses` | {'int': 3443} |
| `unrecognizedNodePssKb` | {'int': 3443} |
| `webBotAuthPssKb` | {'int': 3443} |
| `windowRouterPssKb` | {'int': 3443} |
| `xfcePanelPssKb` | {'int': 3443} |
| `xvfbPssKb` | {'int': 3443} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 822} |
| `kind` | {'str': 822} |
| `source` | {'str': 822} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3443 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
