# sandbox_telemetry_parse — 2026-12-16 15:20:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3753224 lines=8192
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3659 |
| `process_role_sample` | 3659 |
| `store_fuse_start` | 864 |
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
| `chromeBrowserPssKb` | {'int': 3659} |
| `chromeGpuPssKb` | {'int': 3659} |
| `chromeOtherPssKb` | {'int': 3659} |
| `chromeProcesses` | {'int': 3659} |
| `chromeProfiles` | {'int': 3659} |
| `chromeRendererMaxPssKb` | {'int': 3659} |
| `chromeRendererPssKb` | {'int': 3659} |
| `chromeRenderers` | {'int': 3659} |
| `chromeTabs` | {'int': 3659} |
| `chromeTabsProbedProfiles` | {'int': 3659} |
| `chromeUtilityPssKb` | {'int': 3659} |
| `desktopPssKb` | {'int': 3659} |
| `hostPssKb` | {'int': 3659} |
| `kind` | {'str': 3659} |
| `memAvailableKb` | {'int': 3659} |
| `memTotalKb` | {'int': 3659} |
| `otherPssKb` | {'int': 3659} |
| `processes` | {'int': 3659} |
| `pssFallbackProcesses` | {'int': 3659} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3659} |
| `boundedLogPssKb` | {'int': 3659} |
| `boxNodeOtherPssKb` | {'int': 3659} |
| `cookiePersistPssKb` | {'int': 3659} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3659} |
| `execDaemonWindowProcesses` | {'int': 3659} |
| `execDaemonWindowPssKb` | {'int': 3659} |
| `kind` | {'str': 3659} |
| `playwrightServerPssKb` | {'int': 3659} |
| `playwrightWorkerPssKb` | {'int': 3659} |
| `sandHostPssKb` | {'int': 3659} |
| `sessionSyncPssKb` | {'int': 3659} |
| `supervisorPssKb` | {'int': 3659} |
| `uaGovernorPssKb` | {'int': 3659} |
| `unrecognizedNodeProcesses` | {'int': 3659} |
| `unrecognizedNodePssKb` | {'int': 3659} |
| `webBotAuthPssKb` | {'int': 3659} |
| `windowRouterPssKb` | {'int': 3659} |
| `xfcePanelPssKb` | {'int': 3659} |
| `xvfbPssKb` | {'int': 3659} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 864} |
| `kind` | {'str': 864} |
| `source` | {'str': 864} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3659 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
