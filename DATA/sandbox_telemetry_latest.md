# sandbox_telemetry_parse — 2026-12-15 16:26:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2756010 lines=6047
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2688 |
| `process_role_sample` | 2688 |
| `store_fuse_start` | 661 |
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
| `chromeBrowserPssKb` | {'int': 2688} |
| `chromeGpuPssKb` | {'int': 2688} |
| `chromeOtherPssKb` | {'int': 2688} |
| `chromeProcesses` | {'int': 2688} |
| `chromeProfiles` | {'int': 2688} |
| `chromeRendererMaxPssKb` | {'int': 2688} |
| `chromeRendererPssKb` | {'int': 2688} |
| `chromeRenderers` | {'int': 2688} |
| `chromeTabs` | {'int': 2688} |
| `chromeTabsProbedProfiles` | {'int': 2688} |
| `chromeUtilityPssKb` | {'int': 2688} |
| `desktopPssKb` | {'int': 2688} |
| `hostPssKb` | {'int': 2688} |
| `kind` | {'str': 2688} |
| `memAvailableKb` | {'int': 2688} |
| `memTotalKb` | {'int': 2688} |
| `otherPssKb` | {'int': 2688} |
| `processes` | {'int': 2688} |
| `pssFallbackProcesses` | {'int': 2688} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2688} |
| `boundedLogPssKb` | {'int': 2688} |
| `boxNodeOtherPssKb` | {'int': 2688} |
| `cookiePersistPssKb` | {'int': 2688} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2688} |
| `execDaemonWindowProcesses` | {'int': 2688} |
| `execDaemonWindowPssKb` | {'int': 2688} |
| `kind` | {'str': 2688} |
| `playwrightServerPssKb` | {'int': 2688} |
| `playwrightWorkerPssKb` | {'int': 2688} |
| `sandHostPssKb` | {'int': 2688} |
| `sessionSyncPssKb` | {'int': 2688} |
| `supervisorPssKb` | {'int': 2688} |
| `uaGovernorPssKb` | {'int': 2688} |
| `unrecognizedNodeProcesses` | {'int': 2688} |
| `unrecognizedNodePssKb` | {'int': 2688} |
| `webBotAuthPssKb` | {'int': 2688} |
| `windowRouterPssKb` | {'int': 2688} |
| `xfcePanelPssKb` | {'int': 2688} |
| `xvfbPssKb` | {'int': 2688} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 661} |
| `kind` | {'str': 661} |
| `source` | {'str': 661} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2688 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
