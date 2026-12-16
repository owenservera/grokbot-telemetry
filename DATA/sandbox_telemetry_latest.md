# sandbox_telemetry_parse — 2026-12-16 22:57:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4106621 lines=8942
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4004 |
| `process_role_sample` | 4004 |
| `store_fuse_start` | 924 |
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
| `chromeBrowserPssKb` | {'int': 4004} |
| `chromeGpuPssKb` | {'int': 4004} |
| `chromeOtherPssKb` | {'int': 4004} |
| `chromeProcesses` | {'int': 4004} |
| `chromeProfiles` | {'int': 4004} |
| `chromeRendererMaxPssKb` | {'int': 4004} |
| `chromeRendererPssKb` | {'int': 4004} |
| `chromeRenderers` | {'int': 4004} |
| `chromeTabs` | {'int': 4004} |
| `chromeTabsProbedProfiles` | {'int': 4004} |
| `chromeUtilityPssKb` | {'int': 4004} |
| `desktopPssKb` | {'int': 4004} |
| `hostPssKb` | {'int': 4004} |
| `kind` | {'str': 4004} |
| `memAvailableKb` | {'int': 4004} |
| `memTotalKb` | {'int': 4004} |
| `otherPssKb` | {'int': 4004} |
| `processes` | {'int': 4004} |
| `pssFallbackProcesses` | {'int': 4004} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4004} |
| `boundedLogPssKb` | {'int': 4004} |
| `boxNodeOtherPssKb` | {'int': 4004} |
| `cookiePersistPssKb` | {'int': 4004} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4004} |
| `execDaemonWindowProcesses` | {'int': 4004} |
| `execDaemonWindowPssKb` | {'int': 4004} |
| `kind` | {'str': 4004} |
| `playwrightServerPssKb` | {'int': 4004} |
| `playwrightWorkerPssKb` | {'int': 4004} |
| `sandHostPssKb` | {'int': 4004} |
| `sessionSyncPssKb` | {'int': 4004} |
| `supervisorPssKb` | {'int': 4004} |
| `uaGovernorPssKb` | {'int': 4004} |
| `unrecognizedNodeProcesses` | {'int': 4004} |
| `unrecognizedNodePssKb` | {'int': 4004} |
| `webBotAuthPssKb` | {'int': 4004} |
| `windowRouterPssKb` | {'int': 4004} |
| `xfcePanelPssKb` | {'int': 4004} |
| `xvfbPssKb` | {'int': 4004} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 924} |
| `kind` | {'str': 924} |
| `source` | {'str': 924} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4004 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
