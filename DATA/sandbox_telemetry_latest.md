# sandbox_telemetry_parse — 2026-12-15 01:28:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2119333 lines=4658
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2069 |
| `process_role_sample` | 2069 |
| `store_fuse_start` | 512 |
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
| `chromeBrowserPssKb` | {'int': 2069} |
| `chromeGpuPssKb` | {'int': 2069} |
| `chromeOtherPssKb` | {'int': 2069} |
| `chromeProcesses` | {'int': 2069} |
| `chromeProfiles` | {'int': 2069} |
| `chromeRendererMaxPssKb` | {'int': 2069} |
| `chromeRendererPssKb` | {'int': 2069} |
| `chromeRenderers` | {'int': 2069} |
| `chromeTabs` | {'int': 2069} |
| `chromeTabsProbedProfiles` | {'int': 2069} |
| `chromeUtilityPssKb` | {'int': 2069} |
| `desktopPssKb` | {'int': 2069} |
| `hostPssKb` | {'int': 2069} |
| `kind` | {'str': 2069} |
| `memAvailableKb` | {'int': 2069} |
| `memTotalKb` | {'int': 2069} |
| `otherPssKb` | {'int': 2069} |
| `processes` | {'int': 2069} |
| `pssFallbackProcesses` | {'int': 2069} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2069} |
| `boundedLogPssKb` | {'int': 2069} |
| `boxNodeOtherPssKb` | {'int': 2069} |
| `cookiePersistPssKb` | {'int': 2069} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2069} |
| `execDaemonWindowProcesses` | {'int': 2069} |
| `execDaemonWindowPssKb` | {'int': 2069} |
| `kind` | {'str': 2069} |
| `playwrightServerPssKb` | {'int': 2069} |
| `playwrightWorkerPssKb` | {'int': 2069} |
| `sandHostPssKb` | {'int': 2069} |
| `sessionSyncPssKb` | {'int': 2069} |
| `supervisorPssKb` | {'int': 2069} |
| `uaGovernorPssKb` | {'int': 2069} |
| `unrecognizedNodeProcesses` | {'int': 2069} |
| `unrecognizedNodePssKb` | {'int': 2069} |
| `webBotAuthPssKb` | {'int': 2069} |
| `windowRouterPssKb` | {'int': 2069} |
| `xfcePanelPssKb` | {'int': 2069} |
| `xvfbPssKb` | {'int': 2069} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 512} |
| `kind` | {'str': 512} |
| `source` | {'str': 512} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2069 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
