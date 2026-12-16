# sandbox_telemetry_parse — 2026-12-16 21:57:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4060438 lines=8843
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3959 |
| `process_role_sample` | 3959 |
| `store_fuse_start` | 915 |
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
| `chromeBrowserPssKb` | {'int': 3959} |
| `chromeGpuPssKb` | {'int': 3959} |
| `chromeOtherPssKb` | {'int': 3959} |
| `chromeProcesses` | {'int': 3959} |
| `chromeProfiles` | {'int': 3959} |
| `chromeRendererMaxPssKb` | {'int': 3959} |
| `chromeRendererPssKb` | {'int': 3959} |
| `chromeRenderers` | {'int': 3959} |
| `chromeTabs` | {'int': 3959} |
| `chromeTabsProbedProfiles` | {'int': 3959} |
| `chromeUtilityPssKb` | {'int': 3959} |
| `desktopPssKb` | {'int': 3959} |
| `hostPssKb` | {'int': 3959} |
| `kind` | {'str': 3959} |
| `memAvailableKb` | {'int': 3959} |
| `memTotalKb` | {'int': 3959} |
| `otherPssKb` | {'int': 3959} |
| `processes` | {'int': 3959} |
| `pssFallbackProcesses` | {'int': 3959} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3959} |
| `boundedLogPssKb` | {'int': 3959} |
| `boxNodeOtherPssKb` | {'int': 3959} |
| `cookiePersistPssKb` | {'int': 3959} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3959} |
| `execDaemonWindowProcesses` | {'int': 3959} |
| `execDaemonWindowPssKb` | {'int': 3959} |
| `kind` | {'str': 3959} |
| `playwrightServerPssKb` | {'int': 3959} |
| `playwrightWorkerPssKb` | {'int': 3959} |
| `sandHostPssKb` | {'int': 3959} |
| `sessionSyncPssKb` | {'int': 3959} |
| `supervisorPssKb` | {'int': 3959} |
| `uaGovernorPssKb` | {'int': 3959} |
| `unrecognizedNodeProcesses` | {'int': 3959} |
| `unrecognizedNodePssKb` | {'int': 3959} |
| `webBotAuthPssKb` | {'int': 3959} |
| `windowRouterPssKb` | {'int': 3959} |
| `xfcePanelPssKb` | {'int': 3959} |
| `xvfbPssKb` | {'int': 3959} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 915} |
| `kind` | {'str': 915} |
| `source` | {'str': 915} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3959 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
