# sandbox_telemetry_parse — 2026-12-16 21:06:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4021330 lines=8758
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3921 |
| `process_role_sample` | 3921 |
| `store_fuse_start` | 906 |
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
| `chromeBrowserPssKb` | {'int': 3921} |
| `chromeGpuPssKb` | {'int': 3921} |
| `chromeOtherPssKb` | {'int': 3921} |
| `chromeProcesses` | {'int': 3921} |
| `chromeProfiles` | {'int': 3921} |
| `chromeRendererMaxPssKb` | {'int': 3921} |
| `chromeRendererPssKb` | {'int': 3921} |
| `chromeRenderers` | {'int': 3921} |
| `chromeTabs` | {'int': 3921} |
| `chromeTabsProbedProfiles` | {'int': 3921} |
| `chromeUtilityPssKb` | {'int': 3921} |
| `desktopPssKb` | {'int': 3921} |
| `hostPssKb` | {'int': 3921} |
| `kind` | {'str': 3921} |
| `memAvailableKb` | {'int': 3921} |
| `memTotalKb` | {'int': 3921} |
| `otherPssKb` | {'int': 3921} |
| `processes` | {'int': 3921} |
| `pssFallbackProcesses` | {'int': 3921} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3921} |
| `boundedLogPssKb` | {'int': 3921} |
| `boxNodeOtherPssKb` | {'int': 3921} |
| `cookiePersistPssKb` | {'int': 3921} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3921} |
| `execDaemonWindowProcesses` | {'int': 3921} |
| `execDaemonWindowPssKb` | {'int': 3921} |
| `kind` | {'str': 3921} |
| `playwrightServerPssKb` | {'int': 3921} |
| `playwrightWorkerPssKb` | {'int': 3921} |
| `sandHostPssKb` | {'int': 3921} |
| `sessionSyncPssKb` | {'int': 3921} |
| `supervisorPssKb` | {'int': 3921} |
| `uaGovernorPssKb` | {'int': 3921} |
| `unrecognizedNodeProcesses` | {'int': 3921} |
| `unrecognizedNodePssKb` | {'int': 3921} |
| `webBotAuthPssKb` | {'int': 3921} |
| `windowRouterPssKb` | {'int': 3921} |
| `xfcePanelPssKb` | {'int': 3921} |
| `xvfbPssKb` | {'int': 3921} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 906} |
| `kind` | {'str': 906} |
| `source` | {'str': 906} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3921 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
