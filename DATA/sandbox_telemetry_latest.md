# sandbox_telemetry_parse — 2026-12-16 20:23:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3985557 lines=8683
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3886 |
| `process_role_sample` | 3886 |
| `store_fuse_start` | 901 |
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
| `chromeBrowserPssKb` | {'int': 3886} |
| `chromeGpuPssKb` | {'int': 3886} |
| `chromeOtherPssKb` | {'int': 3886} |
| `chromeProcesses` | {'int': 3886} |
| `chromeProfiles` | {'int': 3886} |
| `chromeRendererMaxPssKb` | {'int': 3886} |
| `chromeRendererPssKb` | {'int': 3886} |
| `chromeRenderers` | {'int': 3886} |
| `chromeTabs` | {'int': 3886} |
| `chromeTabsProbedProfiles` | {'int': 3886} |
| `chromeUtilityPssKb` | {'int': 3886} |
| `desktopPssKb` | {'int': 3886} |
| `hostPssKb` | {'int': 3886} |
| `kind` | {'str': 3886} |
| `memAvailableKb` | {'int': 3886} |
| `memTotalKb` | {'int': 3886} |
| `otherPssKb` | {'int': 3886} |
| `processes` | {'int': 3886} |
| `pssFallbackProcesses` | {'int': 3886} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3886} |
| `boundedLogPssKb` | {'int': 3886} |
| `boxNodeOtherPssKb` | {'int': 3886} |
| `cookiePersistPssKb` | {'int': 3886} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3886} |
| `execDaemonWindowProcesses` | {'int': 3886} |
| `execDaemonWindowPssKb` | {'int': 3886} |
| `kind` | {'str': 3886} |
| `playwrightServerPssKb` | {'int': 3886} |
| `playwrightWorkerPssKb` | {'int': 3886} |
| `sandHostPssKb` | {'int': 3886} |
| `sessionSyncPssKb` | {'int': 3886} |
| `supervisorPssKb` | {'int': 3886} |
| `uaGovernorPssKb` | {'int': 3886} |
| `unrecognizedNodeProcesses` | {'int': 3886} |
| `unrecognizedNodePssKb` | {'int': 3886} |
| `webBotAuthPssKb` | {'int': 3886} |
| `windowRouterPssKb` | {'int': 3886} |
| `xfcePanelPssKb` | {'int': 3886} |
| `xvfbPssKb` | {'int': 3886} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 901} |
| `kind` | {'str': 901} |
| `source` | {'str': 901} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3886 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
